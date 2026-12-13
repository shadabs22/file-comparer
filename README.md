# File Comparer

A lightweight, browser-based tool for comparing files or folders side by side. It runs locally in your browser and needs no installation, server, or external dependencies.

## What it does

- Compare a source file or folder with a destination file or folder.
- Recursively scan source folders and match files by their relative paths.
- Show added, removed, and changed lines in a side-by-side diff with line numbers.
- Use a file tree to browse results, search filenames, and expand or collapse folders.
- Fold unchanged sections around changes to keep large diffs readable.
- Optionally ignore whitespace differences or show identical files.

The comparison uses a Myers shortest-edit diff. Line-ending differences are normalized automatically; the whitespace option also collapses runs of whitespace and ignores leading or trailing whitespace on each line.

## Get started

1. Open `COMPARE_tool.html` in a recent version of Google Chrome or Microsoft Edge.
2. Choose a **Source** and a **Destination** using the **File** or **Folder** buttons.
3. Select **Compare**.
4. Choose a result in the left-hand file tree to view its diff.

The browser will ask you to grant access to the selected files or folders. The tool reads them in your browser; it does not upload them to a server.

## Reading the results

- **Left** is the source; **right** is the destination.
- Green lines are additions in the destination; red lines are removals from the source.
- A changed file shows added and removed line counts in the file tree.
- A file that exists in the source but has no matching destination path is marked **only in source**.
- Unchanged files are hidden by default. Enable **show unchanged** to include them.
- Click a folded section to reveal unchanged lines around a diff.

## Notes and limitations

- Folder comparison starts with files found in the **source**. Destination-only files are not currently listed.
- Folder selection requires the File System Access API, available in Chromium-based browsers such as Chrome and Edge. In other browsers, folder comparison may not be available.
- This is a standalone HTML tool; there is no build step or package installation.
