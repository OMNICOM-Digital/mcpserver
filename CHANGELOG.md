# Changelog

Public summary of MCP Server releases. Full release packages are available to subscribers via [omnicom.digital](https://www.omnicom.digital/en/our-services/methodologies-and-tools/glpi/plugins-for-glpi/). Security fixes are published as free security releases for everyone on [GitHub Releases](https://github.com/OMNICOM-Digital/mcpserver/releases); their advisories are public in [Security Advisories](https://github.com/OMNICOM-Digital/mcpserver/security/advisories).

## Support line and release convention

- **Support period:** every release is supported for five years from its release date on [GitHub Releases](https://github.com/OMNICOM-Digital/mcpserver/releases); the 1.x line runs until **2031-12-28** and moves with every release. A security release does not restart the support period of the release it fixes.
- **Feature releases** (`1.x.0`, roughly monthly): new tools and features that fit the existing permission and write-confirmation model. They stay in the 1.x line (each with its own five years of support) and are delivered to subscribers.
- **Patch releases** (`1.x.y`): fixes only, no new features.
- **Security releases:** a patch release that fixes a vulnerability, published as a GitHub Release with the fix as a patch file (and in the release notes), plus a Security Advisory. Free for everyone; it contains the patch, not the full plugin. Subscribers also get the full release through the Support Portal.
- **Tags** are the plain version number without a prefix (for example `1.8.1`), matching the version in `setup.php` and `mcpserver.xml`.
- Entries prefixed **Security:** fix a vulnerability or close a security gap.
- A new line (2.0) is opened only if the security model, authentication or intended use changes substantially; it gets its own support period, announced in advance.

## 1.11.0

- Requires GLPI 11.0.11 or newer, or GLPI 12.0, and PHP 8.2 or newer (GLPI 12 itself needs 8.3). One package for both
- GLPI 12: tools, sign-in and the approval of writes work the same way as on GLPI 11
- Knowledge base on GLPI 12: GLPI 12 replaced categories with parent articles. The AI can file an article under another one, and the preview says who else will see it because of that. An article that has others below it cannot be deleted; the preview says why
- GLPI 12 asks for the password again before changes to users, groups and profiles on its own pages. Writes through MCP Server do not ask, like calls to GLPI's own API; all rights still apply, and the tools that create users and groups or change group membership are off by default
- OLA dates cannot be set on a ticket on GLPI 12, which keeps them with the assigned group
- `glpi_list_overdue_tickets` returns the due date (`time_to_resolve`)
- Fixed: the list of overdue tickets always came back empty (versions 1.2.0 to 1.10.1)
- Fixed: a finished write was reported as failed when only its result card could not be built
- Fixed: adding a user to a group they are already in answers that nothing changed
- Security: a ticket's category and location must be available in the ticket's entity. Before, one from another entity was accepted and its name was shown in the preview (up to 1.10.1)
- Security: a preview no longer shows the name of a user or group the person may not see in GLPI (up to 1.10.1)
- Security: database errors no longer reach the AI client with their SQL statement
- Security: the ticket timeline no longer carries the storage path and checksum of documents
- Upgrade: install the package, run **Update** for MCP Server in Setup > Plugins, clear the GLPI cache and reconnect your AI clients. Moving to GLPI 12: update this plugin first, see the [README](README.md#moving-from-glpi-11-to-glpi-12)

## 1.10.1

Security release for 1.10.0, published as a patch file on GitHub Releases. Free for everyone. No new features, no database change.

- Security: OAuth tokens are now removed when a user is moved to the trash. In 1.10.0 they were kept, and restoring the user from the trash made them valid again. Deactivating and purging a user already removed them
- Security: ticket approvals (`glpi_get_ticket_validations`) are returned only to users who may view approvals in GLPI. Before, anyone who could read the ticket got the approvers and approval comments (since 1.9.0)
- Security: updating a knowledge base article (`glpi_update_knowbase_item`) requires the knowledge base update right, as GLPI's own form. Before, the article's author could edit it, and publish it to the FAQ, without that right (since 1.9.0)
- Security: adding or removing a ticket's requesters and observers (`glpi_add_ticket_actor`, `glpi_remove_ticket_actor`) requires the ticket update right, as GLPI's ticket form. Before, the requester of a new ticket could do it without any update right (since 1.9.0)
- Security: a request whose JSON-RPC `method` is not a string gets the normal `invalid_json_rpc_request` answer instead of an HTTP 500
- Upgrade: apply the patch (or install the full 1.10.1 package), then run **Update** for MCP Server in Setup > Plugins

## 1.10.0

- Requires GLPI 11.0.11 or newer (up to 11.9.x) and PHP 8.1 or newer
- Reading attachments: new tool `glpi_read_document` gives the AI the content of a document attached to a ticket (including its followups, tasks, solutions and approvals) or to a knowledge base article. Text files come back as text, images (PNG, JPEG, GIF, WebP) as an image the AI can see; large files and logs are read in pages or from the end. Images are re-encoded before they leave GLPI, which removes EXIF data. An image pasted into a text shows up for the AI as a marker it can open
- Search finds content, not only titles: knowledge base search looks in the answer too (through GLPI's own knowledge base search), ticket search in the title and description, project search in name, code, description and comment. Up to five search terms in one call
- Last update in ticket lists: `glpi_list_tickets` and `glpi_search_tickets` return the last update, resolution and closing date of each ticket, can filter by any of these dates and sort by last update, opening date or number
- Ticket type and assignee in one call: `glpi_create_ticket` takes the type (Incident or Service request) and a group or technician to assign; the preview shows who will be assigned, including the assignment GLPI takes from the category
- Category search shows each category's group and responsible technician
- Approval card: "Approve and write" and "Don't write" work in Claude Code; the AI's line under the card names the object in the user's language
- Connectivity: Claude's second outbound range `153.61.208.0/20` is recognised and in the suggested firewall rules; Microsoft service tags of 7 December 2026
- Settings: "Allow reading attachment content" (on by default) and "Maximum tokens per document read" in Setup > MCP Server > Behavior, both logged in the History tab
- Fixed: the date filter of `glpi_search_tickets` now works, and `date_to` includes that whole day
- Security: update tools accept only listed fields; internal keys, the entity and the recursive flag cannot be changed through any tool
- Security: field rights that GLPI does not check on update (priority, SLA/OLA, category for the ticket type, FAQ publishing) are checked by the plugin
- Security: assigning on create is checked as in GLPI's ticket form
- Security: reading a document follows GLPI's rights, including private followups; a missing document and one the user may not see give the same answer
- Security: OAuth tokens are removed when a user is deactivated, moved to the trash or purged
- Security: OAuth discovery is built from GLPI's configured URL, not from the request's `Host` header
- Security: creating users no longer takes a password, and a profile is assigned only if it has no more rights than the caller's
- Security: uploads without the document create right only to a ticket the user can see; a failed attachment leaves no orphan document
- Changed result shape: `glpi_search_tickets`, `glpi_search_knowbase` and `glpi_search_projects` return an object instead of a plain list. AI clients adapt on their own; scripts that call these tools directly need a change
- Known limit: text in an attachment the AI reads can try to steer it, like text in a ticket. Switch off "Allow reading attachment content" if attachments must not reach the AI
- Upgrade: run the plugin update in Setup > Plugins, clear the GLPI cache (`php bin/console cache:clear`), then reconnect your AI clients and start a new chat

## 1.9.0

- Requires GLPI 11.0.11 or newer (up to 11.9.x). No GLPI core patch is needed any more
- Write previews laid out like GLPI: in AI clients that support MCP Apps (Claude web and desktop, Microsoft Copilot Studio and others) a write waits for approval in a view that looks like the GLPI form, timeline item, actors or knowledge base article, with before and after values for updates. Approval is given with the buttons in the view. Clients without MCP Apps get the same preview as formatted text and approval in chat
- A write that GLPI would refuse is refused in the preview, with the reason, before anything can be approved
- Writes via AI: Setup > MCP Server lists every write that waited for approval (written, cancelled or failed) with date, user, tool and object. Records are kept 90 days by default (1 to 3650)
- Connectivity: Setup > MCP Server > Connectivity shows which steps of the OAuth and MCP flow reach GLPI from Claude and Microsoft Copilot Studio, runs a guided connection test with a diagnosis, checks GLPI's own configuration and lists the addresses to allow in the firewall. GLPI makes no outbound call for it
- Texts in the GLPI user's language: Slovak, Czech and English (the Connectivity tab is in English for Czech users for now)
- A tool that is not available for the user's profile, or that the admin switched off, is refused with its reason
- Security: the confirmation token is single-use. A repeated call returns the first result and writes nothing, also after the token expired; only the token's SHA-256 is stored
- Security: deleting a knowledge base article and removing a ticket actor are switched off by default, also on upgrade. Admins switch them on in Setup > MCP Server
- Security: deleting a knowledge base article requires the profile right to purge knowledge base articles, as in GLPI
- Security: a user who is deactivated, deleted or outside their validity dates in GLPI is refused at once, even with a valid OAuth token
- Security: write arguments are validated against the tool's schema before a preview is offered
- Known limit: the approval protects against mistakes, it is not a security boundary. The server cannot tell a click on Approve from an approval sent by the AI client on its own. Give accounts used with AI only the rights they need, and keep delete and administration tools switched off unless needed
- Upgrade: run the plugin update in Setup > Plugins, clear the GLPI cache (`php bin/console cache:clear`), then reconnect your AI clients and start a new chat

## 1.8.0

- Write confirmation: every write tool now first returns a preview of exactly what it will write (targets resolved to names, before and after values for updates, a warning for destructive actions) and only writes after the person approves. On by default; admins can switch it off under Setup > MCP Server > Behavior for unattended agents
- Language check for public followups and solutions: if the text is not in the ticket requester's GLPI language, nothing is written and the person chooses whether to keep the original language or write in the requester's. On by default, switchable under Setup > MCP Server > Behavior
- Changes to both switches are recorded in the History tab
- Includes all 1.7.1 fixes
- Upgrade: run the plugin update in Setup > Plugins, clear the GLPI cache, and reconnect your AI clients

## 1.7.1

- Fix: `glpi_submit_form` no longer fails with a server error when an Item question gets an empty answer
- Unexpected errors in any tool now return a clean tool error instead of an HTTP 500
- Answers to Item questions are validated (format and item type) before the form is submitted

## 1.7.0

- New write tool `glpi_add_ticket_actor`: add a requester or observer to a ticket

## 1.6.0

- New write tool `glpi_remove_ticket_actor`
- Security: `glpi_assign_ticket` now checks that the caller has READ access to the ticket's entity before assigning
- `glpi_assign_ticket` validates assignees the same way the GLPI UI does

## 1.5.0

- New read tool `glpi_search_groups`

## 1.4.5

- Fix: `glpi_assign_ticket` no longer removes existing requesters or observers; new optional `mode` (add or replace)

## 1.4.4

- `glpi_get_ticket` returns the ticket's entity (name and full path)

## 1.4.1 - 1.4.3

- Fixes to the 1.4.0 tooling: category candidate scoping, central-only hints, and ticket details are no longer hidden behind the category choice prompt

## 1.4.0

- Six new read tools for administration and ITIL categories: `glpi_list_entities`, `glpi_get_entity`, `glpi_get_session_context`, `glpi_search_itil_categories`, `glpi_get_itil_category`, `glpi_analyze_itil_ticket_category`

## 1.3.0

- Security: remediates all 17 findings from an independent external security review, including a private followup/task visibility gap and missing entity and rights checks on write actions
- Security: user creation, group creation, group membership, and URL-based document upload ship disabled by default; admins enable each one explicitly from Setup > MCP Server
