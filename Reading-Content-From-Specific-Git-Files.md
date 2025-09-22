```
package example.example;

import java.io.BufferedReader;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.nio.file.FileSystems;
import java.nio.file.Path;
import java.nio.file.PathMatcher;
import java.text.MessageFormat;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.function.Predicate;
import java.util.function.Supplier;
import java.util.stream.Collectors;
import java.util.stream.Stream;

import javax.annotation.Nullable;

import org.apache.commons.io.IOUtils;
import org.eclipse.jgit.api.Git;
import org.eclipse.jgit.api.errors.GitAPIException;
import org.eclipse.jgit.api.errors.PatchApplyException;
import org.eclipse.jgit.diff.DiffEntry.ChangeType;
import org.eclipse.jgit.diff.RawText;
import org.eclipse.jgit.internal.JGitText;
import org.eclipse.jgit.internal.storage.dfs.DfsRepositoryDescription;
import org.eclipse.jgit.internal.storage.dfs.InMemoryRepository;
import org.eclipse.jgit.lib.ObjectId;
import org.eclipse.jgit.lib.ObjectLoader;
import org.eclipse.jgit.patch.FileHeader;
import org.eclipse.jgit.patch.FormatError;
import org.eclipse.jgit.patch.FormatError.Severity;
import org.eclipse.jgit.patch.HunkHeader;
import org.eclipse.jgit.patch.Patch;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.revwalk.RevTree;
import org.eclipse.jgit.revwalk.RevWalk;
import org.eclipse.jgit.transport.RefSpec;
import org.eclipse.jgit.transport.UsernamePasswordCredentialsProvider;
import org.eclipse.jgit.treewalk.TreeWalk;
import org.eclipse.jgit.treewalk.filter.AndTreeFilter;
import org.eclipse.jgit.treewalk.filter.NotTreeFilter;
import org.eclipse.jgit.treewalk.filter.OrTreeFilter;
import org.eclipse.jgit.treewalk.filter.PathFilter;
import org.eclipse.jgit.treewalk.filter.TreeFilter;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.google.common.base.MoreObjects;

public class ExampleGitFileAccess {

    private static final Collection<String> SKIPPABLE_DIRECTORIES = matchAnyDirectory(".github", ".mvn", "src", "node_modules");

    public static Collection<String> matchAnyDirectory(String... directoryNames) {
        Objects.requireNonNull(directoryNames);

        return Stream.of(directoryNames)
                .flatMap(fileName -> matchAnyDirectory(fileName).stream())
                .collect(Collectors.toSet());
    }

    public static Collection<PathMatcher> toGlobPatterns(Collection<String> filePatterns) {
        Objects.requireNonNull(filePatterns);

        return filePatterns.stream()
                .map(pattern -> FileSystems.getDefault().getPathMatcher("glob:" + pattern.trim().toLowerCase()))
                .collect(Collectors.toList());
    }

    public Map<Path, String> getFileContent(GitAccess access, String commitSha, Collection<String> interestingFilenamePatterns, Optional<PatchFile> patchFile)
            throws IOException, GitAPIException {
        Objects.requireNonNull(access);
        Objects.requireNonNull(commitSha);
        Objects.requireNonNull(interestingFilenamePatterns);
        Objects.requireNonNull(patchFile);

        Map<Path, String> result = new HashMap<>();

        DfsRepositoryDescription repoDesc = new DfsRepositoryDescription();
        InMemoryRepository repo = new InMemoryRepository(repoDesc);

        try (Git git = new Git(repo)) {
            git.fetch()
                    .setRemote(access.getGitHttpCloneUrl())
                    .setDepth(1)
                    .setRefSpecs(new RefSpec("+refs/heads/*:refs/remotes/origin/*"))
                    .setCredentialsProvider(new UsernamePasswordCredentialsProvider(access.getUsername(), access.getPasswordSupplier().get()))
                    .call();
        }

        Collection<String> filePatternsToLookup = new HashSet<>();
        filePatternsToLookup.addAll(interestingFilenamePatterns);

        patchFile.ifPresent(pf -> {
            Collection<Path> additionalPaths = pf.getRenamedToPattern(interestingFilenamePatterns);

            Collection<String> additionalPatterns = additionalPaths.stream()
                    .map(Path::toString)
                    .collect(Collectors.toList());

            filePatternsToLookup.addAll(additionalPatterns);
        });

        TreeFilter[] pathFilters = filePatternsToLookup.stream()
                .map(PathFilter::create)
                .toArray(TreeFilter[]::new);

        TreeFilter[] skipFilters = SKIPPABLE_DIRECTORIES.stream()
                .map(PathFilter::create)
                .map(NotTreeFilter::create)
                .toArray(TreeFilter[]::new);

        TreeFilter matchFilter = OrTreeFilter.create(pathFilters);
        TreeFilter skipFilter = OrTreeFilter.create(skipFilters);

        TreeFilter filter = AndTreeFilter.create(matchFilter, skipFilter);

        repo.getObjectDatabase();

        ObjectId lastCommitId = repo.resolve(commitSha);

        if (lastCommitId == null) {
            throw new IllegalStateException("Unable to resolve commit " + commitSha);
        }

        try (RevWalk revWalk = new RevWalk(repo); TreeWalk treeWalk = new TreeWalk(repo)) {
            RevCommit commit = revWalk.parseCommit(lastCommitId);
            RevTree tree = commit.getTree();

            treeWalk.addTree(tree);
            treeWalk.setRecursive(true);
            treeWalk.setFilter(filter);

            while (treeWalk.next()) {
                ObjectId objectId = treeWalk.getObjectId(0);
                ObjectLoader loader = repo.open(objectId);

                try (BufferedReader reader = new BufferedReader(
                        new InputStreamReader(loader.openStream(), StandardCharsets.UTF_8))) {
                    Path path = Path.of(treeWalk.getPathString());
                    String content = reader.lines()
                            .collect(Collectors.joining("\n"));

                    result.put(path, content);
                }
            }
        }

        Map<Path, String> originalResult = result;

        Map<Path, String> patchedResults = patchFile
                .map(pf -> pf.applyPatch(originalResult, interestingFilenamePatterns))
                .orElse(originalResult);

        if (patchFile.isPresent()) {
            Collection<PathMatcher> matchers = toGlobPatterns(interestingFilenamePatterns);

            Collection<Path> additionalPaths = patchedResults.keySet()
                    .stream()
                    .filter(path -> !matchers.stream().anyMatch(m -> m.matches(path)))
                    .collect(Collectors.toSet());

            additionalPaths.forEach(patchedResults::remove);
        }

        return patchedResults;
    }

    public class GitAccess {

        private final String gitHttpCloneUrl;

        private final String username;

        private final Supplier<String> passwordSupplier;

        public GitAccess(String gitHttpCloneUrl, String username, Supplier<String> passwordSupplier) {
            this.gitHttpCloneUrl = Objects.requireNonNull(gitHttpCloneUrl);
            this.username = Objects.requireNonNull(username);
            this.passwordSupplier = Objects.requireNonNull(passwordSupplier);
        }

        public String getGitHttpCloneUrl() {
            return gitHttpCloneUrl;
        }

        public String getUsername() {
            return username;
        }

        public Supplier<String> getPasswordSupplier() {
            return passwordSupplier;
        }

        @Override
        public int hashCode() {
            return Objects.hash(getGitHttpCloneUrl(),
                    getUsername(),
                    getPasswordSupplier());
        }

        @Override
        public boolean equals(@Nullable Object obj) {
            boolean result = false;

            if (obj instanceof GitAccess) {
                GitAccess compare = (GitAccess) obj;

                result = Objects.equals(compare.getGitHttpCloneUrl(), getGitHttpCloneUrl())
                        && Objects.equals(compare.getUsername(), getUsername())
                        && Objects.equals(compare.getPasswordSupplier(), getPasswordSupplier());
            }

            return result;
        }

        @Override
        public String toString() {
            return MoreObjects.toStringHelper(getClass())
                    .omitNullValues()
                    .add("gitHttpCloneUrl", getGitHttpCloneUrl())
                    .add("username", getUsername())
                    .add("passwordSupplier", getPasswordSupplier())
                    .toString();
        }

    }

    public class PatchFile {

        private static final byte[] NO_EOL = "\\ No newline at end of file".getBytes(StandardCharsets.US_ASCII);

        /** Logger reference to output information to the application log files */
        private final Logger logger = LoggerFactory.getLogger(getClass());

        private final Patch patch;

        public PatchFile(String patchContents) throws IOException {
            // If there is a patch file, we need to check out the files changed in order to apply it
            patch = new Patch();
            patch.parse(IOUtils.toInputStream(patchContents, StandardCharsets.UTF_8));

            // Check for patch error(s)
            Collection<FormatError> patchErrors = patch.getErrors()
                    .stream()
                    .filter(e -> Severity.ERROR.equals(e.getSeverity()))
                    .collect(Collectors.toList());

            patch.getErrors()
                    .stream()
                    .filter(e -> Severity.WARNING.equals(e.getSeverity()))
                    .map(fe -> "['" + fe.getLineText() + "': " + fe.getMessage() + "]")
                    .forEach(message -> logger.warn("Issue parsing patch file: {}", message));

            if (!patchErrors.isEmpty()) {
                String messages = patchErrors.stream()
                        .map(fe -> "['" + fe.getLineText() + "': " + fe.getMessage() + "]")
                        .collect(Collectors.joining(",", "(", ")"));

                throw new IOException(messages);
            }
        }

        public Collection<Path> getPatchedFiles() {
            return patch.getFiles()
                    .stream()
                    .flatMap(fh -> {
                        Collection<String> paths = new LinkedList<>();

                        if (ChangeType.ADD.equals(fh.getChangeType()) || ChangeType.COPY.equals(fh.getChangeType())) {
                            // Use new for copy as the old is unmodified, its effectively an add
                            paths.add(fh.getNewPath());
                        } else if (ChangeType.RENAME.equals(fh.getChangeType())) {
                            paths.add(fh.getOldPath());
                            paths.add(fh.getNewPath());
                        } else {
                            paths.add(fh.getOldPath());
                        }

                        return paths.stream();
                    })
                    .map(Path::of)
                    .collect(Collectors.toSet());
        }

        public Collection<Path> getRenamedToPattern(Collection<String> interestingFilenamePatterns) {
            Objects.requireNonNull(interestingFilenamePatterns);
            Predicate<Path> interestingPathMatcher = getInterestingPathMatcher(interestingFilenamePatterns);

            return patch.getFiles()
                    .stream()
                    .flatMap(fh -> {
                        Collection<String> paths = new LinkedList<>();

                        if (ChangeType.RENAME.equals(fh.getChangeType())
                                && interestingPathMatcher.test(Path.of(fh.getNewPath()))
                                && !interestingPathMatcher.test(Path.of(fh.getOldPath()))) {
                            paths.add(fh.getOldPath());
                        }

                        return paths.stream();
                    })
                    .map(Path::of)
                    .collect(Collectors.toSet());
        }

        public Map<Path, String> applyPatch(Map<Path, String> originalContent, Collection<String> interestingFilenamePatterns) {
            Objects.requireNonNull(originalContent);
            Objects.requireNonNull(interestingFilenamePatterns);

            Map<Path, String> updatedContent = new HashMap<>(originalContent);
            Predicate<Path> interestingPathMatcher = getInterestingPathMatcher(interestingFilenamePatterns);

            for (FileHeader fileHeader : patch.getFiles()) {
                Path oldPath = Path.of(fileHeader.getOldPath());
                Path newPath = Path.of(fileHeader.getNewPath());

                if (ChangeType.ADD.equals(fileHeader.getChangeType()) || ChangeType.COPY.equals(fileHeader.getChangeType())) {
                    if (interestingPathMatcher.test(newPath)) {
                        try {
                            // TODO romeara FB Does COPY include copied contents in the patch, or do we need to be able to lookup additional
                            // contents?
                            updatedContent.put(newPath, modifyText("", fileHeader));
                        } catch (IOException | PatchApplyException e) {
                            throw new RuntimeException("Error applying patch contents (add/copy)", e);
                        }
                    }
                } else if (ChangeType.DELETE.equals(fileHeader.getChangeType())) {
                    updatedContent.remove(oldPath);
                } else if (ChangeType.MODIFY.equals(fileHeader.getChangeType())) {
                    String originalTextContent = updatedContent.get(oldPath);

                    if (originalTextContent != null) {
                        try {
                            String newTextContent = modifyText(originalTextContent, fileHeader);

                            updatedContent.put(oldPath, newTextContent);
                        } catch (IOException | PatchApplyException e) {
                            throw new RuntimeException("Error applying patch contents (modify)", e);
                        }
                    }
                } else if (ChangeType.RENAME.equals(fileHeader.getChangeType())) {
                    String originalTextContent = updatedContent.remove(oldPath);

                    if (originalTextContent != null && interestingPathMatcher.test(newPath)) {
                        try {
                            String newTextContent = modifyText(originalTextContent, fileHeader);

                            updatedContent.put(newPath, newTextContent);
                        } catch (IOException | PatchApplyException e) {
                            throw new RuntimeException("Error applying patch contents (modify)", e);
                        }
                    }
                } else {
                    logger.error("Unrecognized patch change type: {}", fileHeader.getChangeType());

                    throw new RuntimeException("Unrecognized patch change type: " + fileHeader.getChangeType(), null);
                }
            }

            return updatedContent;
        }

        private Predicate<Path> getInterestingPathMatcher(Collection<String> interestingFilenamePatterns) {
            Collection<PathMatcher> matchers = toGlobPatterns(interestingFilenamePatterns);

            return path -> {
                return matchers.stream()
                        .anyMatch(matcher -> matcher.matches(path));
            };
        }

        private String modifyText(String originalContent, FileHeader fh) throws IOException, PatchApplyException {
            if (!ChangeType.MODIFY.equals(fh.getChangeType())
                    && !ChangeType.ADD.equals(fh.getChangeType())
                    && !ChangeType.COPY.equals(fh.getChangeType())
                    && !ChangeType.RENAME.equals(fh.getChangeType())) {
                logger.warn("Unhandled change type: {}", fh.getChangeType());

                return originalContent;
            }

            RawText rt = new RawText(originalContent.getBytes());
            List<ByteBuffer> oldLines = new ArrayList<>(rt.size());
            for (int i = 0; i < rt.size(); i++) {
                oldLines.add(rt.getRawString(i));
            }

            List<ByteBuffer> newLines = new ArrayList<>(oldLines);
            int afterLastHunk = 0;
            int lineNumberShift = 0;
            int lastHunkNewLine = -1;
            boolean lastWasRemoval = false;

            boolean noNewLineAtEndOfNew = false;

            for (HunkHeader hh : fh.getHunks()) {
                // We assume hunks to be ordered
                if (hh.getNewStartLine() <= lastHunkNewLine) {
                    throw new PatchApplyException(MessageFormat.format(JGitText.get().patchApplyException, hh));
                }
                lastHunkNewLine = hh.getNewStartLine();

                byte[] b = new byte[hh.getEndOffset() - hh.getStartOffset()];
                System.arraycopy(hh.getBuffer(), hh.getStartOffset(), b, 0, b.length);
                RawText hrt = new RawText(b);

                List<ByteBuffer> hunkLines = new ArrayList<>(hrt.size());
                for (int i = 0; i < hrt.size(); i++) {
                    hunkLines.add(hrt.getRawString(i));
                }

                if (hh.getNewStartLine() == 0) {
                    // Must be the single hunk for clearing all content
                    if (fh.getHunks().size() == 1
                            && canApplyAt(hunkLines, newLines, 0)) {
                        newLines.clear();
                        break;
                    }
                    throw new PatchApplyException(MessageFormat.format(JGitText.get().patchApplyException, hh));
                }
                // Hunk lines as reported by the hunk may be off, so don't rely on
                // them.
                int applyAt = hh.getNewStartLine() - 1 + lineNumberShift;
                // But they definitely should not go backwards.
                if (applyAt < afterLastHunk && lineNumberShift < 0) {
                    applyAt = hh.getNewStartLine() - 1;
                    lineNumberShift = 0;
                }
                if (applyAt < afterLastHunk) {
                    throw new PatchApplyException(MessageFormat.format(JGitText.get().patchApplyException, hh));
                }
                boolean applies = false;
                int oldLinesInHunk = hh.getLinesContext() + hh.getOldImage().getLinesDeleted();
                if (oldLinesInHunk <= 1) {
                    // Don't shift hunks without context lines. Just try the
                    // position corrected by the current lineNumberShift, and if
                    // that fails, the position recorded in the hunk header.
                    applies = canApplyAt(hunkLines, newLines, applyAt);
                    if (!applies && lineNumberShift != 0) {
                        applyAt = hh.getNewStartLine() - 1;
                        applies = applyAt >= afterLastHunk && canApplyAt(hunkLines, newLines, applyAt);
                    }
                } else {
                    int maxShift = applyAt - afterLastHunk;
                    for (int shift = 0; shift <= maxShift; shift++) {
                        if (canApplyAt(hunkLines, newLines, applyAt - shift)) {
                            applies = true;
                            applyAt -= shift;
                            break;
                        }
                    }
                    if (!applies) {
                        // Try shifting the hunk downwards
                        applyAt = hh.getNewStartLine() - 1 + lineNumberShift;
                        maxShift = newLines.size() - applyAt - oldLinesInHunk;
                        for (int shift = 1; shift <= maxShift; shift++) {
                            if (canApplyAt(hunkLines, newLines, applyAt + shift)) {
                                applies = true;
                                applyAt += shift;
                                break;
                            }
                        }
                    }
                }
                if (!applies) {
                    throw new PatchApplyException(MessageFormat.format(JGitText.get().patchApplyException, hh));
                }
                // Hunk applies at applyAt. Apply it, and update afterLastHunk and
                // lineNumberShift
                lineNumberShift = applyAt - hh.getNewStartLine() + 1;
                int sz = hunkLines.size();
                for (int j = 1; j < sz; j++) {
                    ByteBuffer hunkLine = hunkLines.get(j);
                    if (!hunkLine.hasRemaining()) {
                        // Completely empty line; accept as empty context line
                        applyAt++;
                        lastWasRemoval = false;
                        continue;
                    }
                    switch (hunkLine.array()[hunkLine.position()]) {
                    case ' ':
                        applyAt++;
                        lastWasRemoval = false;
                        break;
                    case '-':
                        newLines.remove(applyAt);
                        lastWasRemoval = true;
                        break;
                    case '+':
                        newLines.add(applyAt++, slice(hunkLine, 1));
                        lastWasRemoval = false;
                        break;
                    case '\\':
                        if (!lastWasRemoval && isNoNewlineAtEnd(hunkLine)) {
                            noNewLineAtEndOfNew = true;
                        }
                        break;
                    default:
                        break;
                    }
                }
                afterLastHunk = applyAt;
            }

            // If the last line should have a newline, add a null sentinel
            if (lastHunkNewLine >= 0 && afterLastHunk == newLines.size()) {
                // Last line came from the patch
                if (!noNewLineAtEndOfNew) {
                    newLines.add(null);
                }
            } else if (!rt.isMissingNewlineAtEnd()) {
                newLines.add(null);
            }

            try (ByteArrayOutputStream out = new ByteArrayOutputStream()) {
                for (Iterator<ByteBuffer> l = newLines.iterator(); l.hasNext();) {
                    ByteBuffer line = l.next();
                    if (line == null) {
                        // Must be the marker for the final newline
                        break;
                    }

                    out.write(line.array(), line.position(), line.remaining());

                    if (l.hasNext()) {
                        out.write('\n');
                    }
                }

                return out.toString(StandardCharsets.UTF_8);
            }
        }

        private boolean canApplyAt(List<ByteBuffer> hunkLines, List<ByteBuffer> newLines, int line) {
            int limit = newLines.size();
            int currentPosition = line;

            for (ByteBuffer hunkLine : hunkLines) {
                if (!hunkLine.hasRemaining()) {
                    // Empty line. Accept as empty context line.
                    if (currentPosition >= limit || newLines.get(currentPosition).hasRemaining()) {
                        return false;
                    }

                    currentPosition++;
                    continue;
                }

                byte ch = hunkLine.array()[hunkLine.position()];

                if (ch == ' ' || ch == '-') {
                    if (currentPosition >= limit || !newLines.get(currentPosition).equals(slice(hunkLine, 1))) {
                        return false;
                    }

                    currentPosition++;
                }
            }

            return true;
        }

        private ByteBuffer slice(ByteBuffer b, int off) {
            int newOffset = b.position() + off;
            return ByteBuffer.wrap(b.array(), newOffset, b.limit() - newOffset);
        }

        private boolean isNoNewlineAtEnd(ByteBuffer hunkLine) {
            return Arrays.equals(NO_EOL, 0, NO_EOL.length,
                    hunkLine.array(), hunkLine.position(), hunkLine.limit());
        }
    }

}
