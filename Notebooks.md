# Notebooks

Omnix notes can contain executable Python and JavaScript code cells. Code runs in an isolated browser sandbox, not on the Docker host. The runtime is included in the Docker image; no notebook server, API key or external CDN setup is needed.

## Create and run a cell

1. Open a page under `/notes`.
2. Type `/Python cell` or `/JavaScript cell`, or insert an ordinary Code block.
3. Enter source code. Automatic detection chooses a language; use the language dropdown to override it.
4. Choose **Run**, or press **Shift+Enter** / **Ctrl+Enter** inside the cell.
5. Read printed output, the last expression result or an error below the source.

Other supported languages receive syntax highlighting but are not executable. The editor supports common language aliases when importing Markdown code fences.

## State and controls

Cells of the same language share a kernel while the note stays open. Python and JavaScript have separate kernels. For example, assign `x = 41` in a Python cell and evaluate `x + 1` in another. JavaScript top-level declarations also remain available to later JavaScript cells, and top-level `await` is supported.

**Run all** executes runnable cells in document order and stops on an error or interruption. Cells never run automatically when a note loads, is imported or is restored from history.

- **Stop** terminates the active language worker and resets its variables.
- **Restart kernels** clears the Python and JavaScript kernel state.
- **Clear output** removes the displayed result for one cell.
- **Copy code** copies the source.

Source edits autosave remotely with the rest of the note. Outputs and kernel variables stay in browser memory and are cleared when leaving the note or refreshing. Restarting a kernel clears its variables; existing results can remain visible until cleared. Portable JSON and Markdown exports contain source, not execution state.

## Runtime behavior

Python uses the self-hosted Pyodide 0.29.5 runtime with CPython 3.13 and its bundled standard library. The first Python run downloads the runtime assets from your Omnix instance. JavaScript runs in a separate browser worker.

Code cannot access the app's session cookies, parent document, browser storage or authenticated APIs. Network access is restricted to public runtime assets on your instance. Installing extra packages, accessing host files and interactive input prompts are not supported.

Executable cells are limited to 100,000 source characters. Execution stops after 15 seconds; initial Python startup has a separate 60-second allowance. Displayed output is bounded to approximately 64 KiB / 1,000 chunks. Stopping or timing out resets that language kernel.

## Deployment and troubleshooting

Use the normal [installation](Installation) and [upgrade process](Operations). Existing bind mounts, PostgreSQL and Pocket ID configuration are unchanged. Browser-facing routes do not use an application prefix.

The production image includes runtime assets under `/notebook/`. Preserve those assets and their response headers if you add caching or a tunnel rule. The notebook frame has its own restrictive sandbox policy; the main application keeps its normal script policy.

If Python does not start, refresh the page and retry, check browser WebAssembly support, and check that your tunnel can serve the runtime JavaScript, WebAssembly and standard-library archive. A code error appears below the cell and does not modify its saved source. After stopping a cell, rerun earlier definitions before cells that depend on them.
