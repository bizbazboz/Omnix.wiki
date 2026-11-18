# Notes & Projects

The seven-day completion delay requires migration `0013` from [PR #61](https://github.com/bizbazboz/Omnix/pull/61). Upgrade the server image and allow migrations to run. Earlier releases archive immediately.

Open **Notes & Projects** from All Applications. It uses your existing Pocket ID session; no integration or API key is needed. Pages and projects are private to their owner. Sharing and collaborative editing are not included.

## Folders and pages

Use **New folder** to create a container, then add subfolders and subpages inside it. Folders have a contents list. Pages can also contain subpages, so you can build a Notion-style hierarchy without creating a folder first. The sidebar expands the hierarchy; drag onto a row to nest, or near a row edge to reorder. Page details also has a parent dropdown.

Pages open directly into the editor. There are no Editor, Preview or Markdown view tabs. Markdown typing shortcuts, file import and export remain available. **History** opens a dialog without replacing the editor. Restore creates a new revision.

The block editor supports headings, lists, checklists, toggles, quotes, code, tables, dividers, callouts, images and attachments. Type `/` to insert blocks. Choose **Subpage** to create and link a nested page. Type `@`, use **Link to page**, or choose the slash command to reference another page or folder. Page URLs use stable IDs, so moving or renaming a page does not break links. Backlinks appear in Page details.

Edits save remotely after a short pause. Wait for **Saved** before closing the browser. Pending note saves survive navigation inside Omnix. This is not an offline editor: unsaved buffers live in browser memory, and closing the browser can lose them. Save failures retain the buffer and offer retry, reauthentication and a copy. Conflicts do not silently overwrite the remote version.

Search and Favorites are in the sidebar. Templates include Meeting notes, Project brief and Task notes. Uploads are limited to 5 MiB per file and 20 MiB per user. Non-image files download rather than execute. The encrypted note-storage quota is 32 MiB per user, with a separate 64 MiB revision budget.

Trash remains recoverable without an automatic permanent purge. Restoring a parent restores nested pages trashed with it.

## Workspace references and slash commands

Type `/Email`, `/Calendar event`, `/Issue`, `/Project` or `/Page card` to open a searchable source picker. Choose **Live card** for an embedded preview or **Text link** for a normal link. `/Subpage` creates and links a nested page; `/Today's date` inserts the current date. Existing heading, checklist, table, quote, code and callout commands remain available.

Cards store source IDs and load through the signed-in user's permissions. Email previews use locally cached message data; adding a card does not contact the provider, mark mail read or send anything. Calendar previews use cached occurrences with stable IDs that survive feed reordering. Open a card to navigate to the original email, event, issue, project or page. Email links work outside the first result page; event links select the matching month and occurrence.

Live cards refresh periodically. Disconnected, deleted or inaccessible sources display an unavailable state. References to other users' sources cannot be resolved. Portable archives do not copy email or calendar source content; those references still need the original connected source and owner access. Imported page/project/issue references remap to the newly imported IDs. Markdown exports flatten cards to app links.

The sidebar includes **Find a page**, compact page/folder creation controls and a nested tree. Secondary page actions are in **Page actions**; reordering and nesting block controls are in **More tools**. Menus support Escape and clicking outside, and stay within the mobile viewport.

## Code blocks and notebooks

Code blocks provide syntax highlighting with automatic language detection and a language dropdown for overrides. Python and JavaScript cells support inline execution; use `/Python cell` or `/JavaScript cell`, then **Run**, **Shift+Enter** or **Ctrl+Enter**. See [Notebooks](Notebooks) for state, output and runtime details.

Drag a block handle to reorder it, or click the same handle for **Block settings**. The menu includes insert below, duplicate, move, supported block conversions and delete. It supports arrow-key navigation and Escape.

## Jira-style issues

Create a project with a name and optional short uppercase key, such as `OMN`. A generated key is used when omitted. Issue keys look like `OMN-1`, remain stable when summaries change and are never reused after deletion. Existing project tasks are migrated without changing their identifiers, dates, descriptions or relationships.

Project views are **Board**, **Backlog**, **Issues**, **Overview**, **Notes** and **Archive**. Board lanes resize and wrap to fit the available space, including mobile screens. There is no Gantt view.

Issues have a summary, description, type (Task, Story, Bug, Epic or Subtask), status, priority, parent issue, labels, sprint group, story-point estimate, due date, optional start date, linked page and blockers. Subtasks require a parent; epics are top-level. Parent relationships and blockers must stay within the same project and cannot form cycles.

The workflow is Backlog → To do → In progress → In review → Done, with Blocked available. Drag board cards to update status. Backlog issues are listed separately. Use the status dropdown beside a backlog issue to choose **To do** and put it on the board; there is no separate Move to board button. Sprint names group backlog issues. Sprint grouping does not include sprint start/finish automation or burndown reports.

Click an issue to open its detail dialog. Fields autosave to the server; there is no Save button. The editor shows saving, saved or conflict/error status. Closing flushes pending edits. Resolve revision conflicts rather than overwriting another tab's newer values. Comment drafts remain separate until posted. Search matches keys, summaries, descriptions and labels. Filters stay in the URL when switching views.

Issue details includes child issues, an **Add subtask** or **Add story** action, comments, field-change activity and a copyable deep link. Comments are private journal entries, not messages to collaborators. Up to 500 comments of 5,000 characters are supported per issue. Marking an issue Done sets its progress to 100% and starts a seven-day closure period. It remains on the active board and lists until the deadline; editing other fields or adding comments does not restart the timer. The scheduler archives it after seven days, usually within one minute of the deadline. Archived issues disappear from active views. Use **Archive** to search or open them. Reopening clears the timer and preserves the original key, relationships, comments and activity; closing again starts a new seven-day period. Migration `0013` preserves existing completion timestamps and restores recently closed issues to active views until their deadline. Direct issue links still work. The API task list defaults to active issues; integrations needing completed history must request `?include_archived=true`.

Export issues as CSV. Archiving a project is recoverable from Trash. Deleting an individual issue and its comments is permanent and asks for confirmation. Children remain, with deleted-parent subtasks converted to ordinary tasks.

## Import, backup and deployment

Import & export on the notes landing page downloads an Omnix JSON archive of active pages, folders, projects, issues, comments and attachments. Import creates new IDs and issue keys, and remaps relationships. Activity history is not included in the portable archive; use a database backup for full recovery. Keep plaintext exports private. Archives are limited to 32 MiB. Markdown export is per-page and can flatten rich blocks.

Migration `0007` adds Notes & Projects; `0008` adds folders and issue tracking; `0011` adds notifications; `0012` introduces the archive and `0013` adds the seven-day closure delay. Existing Docker bind mounts and the encryption key remain required. Back up PostgreSQL and `data/app` together before upgrading, as described in [Operations](Operations). Note text, project and issue text, labels, sprint names, comments and attachments are encrypted at rest. No extra service is required.
