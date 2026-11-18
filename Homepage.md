# Homepage

The layout builder requires a version containing [PR #61](https://github.com/bizbazboz/Omnix/pull/61). Earlier releases provide section visibility only; upgrade the server image to use it.

Open `/` for the large dot-font clock, date, unread email count, today's steps, upcoming calendar events, weather, train issues and headlines. Secondary account counts and walking-route configuration stay off the homepage.

Select **Customize** to add, hide, resize and reorder components. Drag a component's handle with a mouse or touch, use its up/down buttons, or focus the handle and use the arrow keys, Home or End. Width choices range from narrow to full-width on desktop; mobile stacks components in your chosen order. Changes save automatically to your signed-in account and follow you across browsers and companion devices. Conflicts offer reloading the saved layout or explicitly replacing it.

**Add widget** restores a missing built-in component or creates **Custom HTML** or a **Website frame**. Custom components have a title, desktop width and height. HTML runs in an isolated, script-enabled frame without access to the workspace document, cookies, storage or native app commands. Website frames require HTTPS, and the destination must permit embedding. Forms, popups and downloads inside these frames are restricted. Update older companions before using custom frames. Keep external content sources you embed trustworthy.

Removing a component offers Undo. **Reset layout** restores the seven built-in components while retaining custom components. Hiding a component does not disconnect its provider or delete its data. You can hide every component and reopen Customize to restore them.

The clock and calendar use the time format and timezone from **Settings → General**. The timezone defaults to the device's IANA timezone when no preference is selected. Configure the underlying news, weather and transport sources in **Settings → Integrations**. Homepage component visibility is controlled by Customize. Existing visibility preferences are preserved until you edit the layout.

Home preferences and custom HTML are private to each account and encrypted in the database. The layout uses an ordered responsive grid rather than overlapping, absolute-positioned components.
