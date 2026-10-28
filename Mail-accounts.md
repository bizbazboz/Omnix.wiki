Open Settings → Integrations. Accounts and mail belong to the signed-in user;
administrators manage provider registration but do not receive a shared inbox.

## Zoho Mail

An administrator first creates a **Server-based Application** in the Zoho API
Console and registers the callback displayed by Omnix:

```text
https://mail.example.com/api/v1/connections/zoho/callback
```

1. Save its client ID, secret and data center in Settings → Integrations.
2. Test region checks connectivity only. Completing authorization validates credentials.
3. Select Connect Zoho, choose the account's data center and approve offline access.
4. Select the discovered mailboxes to enable them.

Supported data centers are Europe, United States, India and Australia. The Zoho
client must permit the selected data center. Tokens and client secrets are encrypted
in PostgreSQL. Access tokens refresh automatically without a container restart.

Use account controls to test, reconnect, rename or disconnect. Reconnecting an
existing Zoho mailbox updates its credentials while retaining its local identity.
After upgrading from the original Inbox-only client, reconnect once and select
the existing mailbox again. Approve message UPDATE and folder CREATE alongside
the existing read/send permissions. Omnix displays a reconnect notice until the
new grant is saved; it cannot add permissions to an old token by refreshing it.
Rotating the secret for the same client takes effect on subsequent refreshes.
Changing client identity requires reconnecting affected grants. When migrating from
older external registration, enter the original client ID/secret once in the app.

Disconnect clears local credentials and attempts remote revocation. A grant shared
by other connected mailboxes is retained for those mailboxes. If remote revocation
cannot be confirmed, remove the grant in Zoho Connected Apps.

[Zoho OAuth documentation](https://www.zoho.com/mail/help/api/using-oauth-2.html)

## IMAP / SMTP

Use the IMAP/SMTP tab and supply an app password, server hostnames and usernames.
Incoming mail uses IMAP 993. Outgoing mail uses implicit TLS 465 or mandatory
STARTTLS 587. Certificates are verified. SMTP sender must match its authenticated
username. Leave one transport blank for read-only or send-only access.

Test and connect checks the transports without sending mail. Reconnect allows
credential updates. Private IP destinations are blocked unless an administrator
adds their exact hostnames under General → Advanced mail access. This is an
outbound network exception, so admit only hosts you operate and trust.

## Reading and organising mail

The sidebar lists Overview and available applications. Select Mail or Calendar to
open that app and its navigation. **All applications** returns to the app list
without changing the open page. Direct app URLs open the matching second tier.
Mail has its own sidebar: mailbox selector, Inbox, Drafts, Sent, Starred, Archive,
Spam, Trash, All mail, Outbox and provider folders. The plus beside Folders creates
a folder in the selected mailbox. Folder and flag actions update the provider
before changing the local index; rejected operations do not pretend to succeed.

Drag the right edge of the main sidebar to resize it, or use its collapse button.
The message list starts narrower and also has a draggable right edge. Widths and
sidebar collapse state are remembered on the device. Resize handles support
Left/Right keys; double-click resets the default width. Settings categories have
their own Hide/Show control.

The sliders button opens mailbox, unread and starred filters, with a Reset filters
control. Mailbox selection is shared with the sidebar and kept in the URL. Empty
Cc fields are hidden in the reader.

HTML messages keep their tables, typography and responsive styles in a sandboxed
frame. Scripts, forms, embedded documents and external stylesheets are removed.
The frame expands to the email's full content height, including image changes and
window resizing; scrolling happens in the reading pane. Only the bundled sizing
helper can execute in the isolated frame, which has no same-origin access.
Original, Dark and Plain text controls affect only the message display. Remote
images remain blocked until **Load remote images** is selected for that message;
loading them can disclose your IP and viewing time to the sender. Embedded CID
images are resolved for supported image types within the inline-image limit.

Search covers indexed subjects, senders, recipients and body text. Ctrl/Cmd+K
focuses search; J/K changes the selected message, C composes, and Escape closes the
reader. Attachment downloads are
authenticated and served as downloads rather than active pages.

## Sender aliases, replies and attachments

Confirmed Zoho account aliases and validated send-as addresses appear in **From**.
They use the existing account connection; do not add each alias as another mailbox.
Replies select the receiving alias when possible. Reply all removes your own
addresses and aliases from Cc. Zoho replies use its reply endpoint; SMTP replies
include In-Reply-To/References when the original message provides a Message-ID.
The worker rechecks sender permission before submitting a message.

Forward copies non-inline attachments into the new draft. Compose supports up to
10 attachments, 10 MiB per file and 20 MiB total. Uploads are encrypted in the
database and restricted to their owner and mailbox. A user can stage up to 50 MiB;
discard unused drafts/attachments to release space. Saved drafts and queued sends
protect referenced attachments from deletion. Incoming downloads are limited to
20 MiB; inline images are limited to 512 KiB each and 2 MiB per message.

## Sending and sync boundaries

The Outbox records queued, accepted, failed and unknown outcomes. Accepted means
the provider accepted submission; it does not prove final delivery. Unknown sends
are never retried automatically. Check the provider Sent folder before resending.

Automatic sync fetches the latest 200 messages per provider folder. Select a
mailbox and folder, reach the last indexed page, and choose **Load older** to queue
another history page. Search operates on this local index. Changes made in another
client appear when the relevant messages are synchronised; this is polling, not
provider push. Mail moved outside the recent sync window or deleted in another
client can leave stale index entries until that history is refreshed.

Zoho saves sent messages at the provider. SMTP attempts to append a copy to the
server's Sent folder; copy failure does not cause a second submission. IMAP moves
require the server's MOVE capability to avoid expunging unrelated deleted mail.
Trash actions are reversible moves; there is no permanent-delete control.

The composer sends plain text. Omnix drafts are local to this workspace and do not
import/edit drafts created in another client. The client does not manage provider
rules, contacts, signatures, shared-mailbox delegation or delivery guarantees.
