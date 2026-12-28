# Aloy changelog

What changed in each Aloy release, newest first.

## v0.8.2 — 2026-12-28

Donna understands the Slack messages that you send her.

Use **Send to Donna** on a Slack message, and Donna puts it on the right account and notes what to do
next. Only the messages that you choose come into Aloy, as before.

### Added

- **Donna finds the account.** She looks in the message, at the person who wrote it and in your context.
  When it is not clear which customer it is about, she asks you.
- **Context for internal messages.** The window of **Send to Donna** has a new optional field, **Context**.
  Use it when a message does not name the customer, for example "Acme, renewal in March".
- **Tasks from a message.** When the message asks for something, Donna makes up to three tasks for it. An
  admin chooses if she makes them at once, asks first or never makes them. It costs 1 credit for each
  message that she reads for tasks. Warnings stay free.

### Changed

- **Add to Aloy has two lists.** Choose the kind of place, then the record. The search is now in the second
  list: open it and type a part of the name. When Donna asks you for the account, her list works the same,
  and your choice counts when you click **Confirm**.

### Fixed

- **A bad connection no longer shows the setup page.** When Aloy cannot connect at the start, it says so and
  offers **Try again**. It goes on by itself when you are online again.
- **A restored issue stays.** A closed issue that you brought back from the archive went away again in the
  next night. Now the time for the automatic archive starts again when you restore it.
- **Requests stay inside your company.** Aloy no longer posts the thread of a feature request in a Slack
  channel that another company can read, also when that company joined the channel later.

## v0.8.1 — 2026-12-28

Aloy tells you when a customer needs you, and why.

Aloy now reads the new messages of your customers and shows warnings, promises and good signs in
their exact words. Donna brings you every open question in one message, and nothing goes to a
customer by itself.

### Added

- **Warnings in the words of your customer.** When a customer may leave, is unhappy or lost trust,
  you see the exact words, who wrote them and a link to the message. When Aloy is not certain, it
  asks **Please check** first. The owner of the account hears once about a serious warning, in the
  Slack channels that an admin confirmed. Aloy reads the messages that come in from this version on.
- **Vibe, Risk and Health, with the reasons.** An account shows how the customer is in three numbers,
  with a line of up to 12 months and the words behind each change. The people count by their
  **Buying role**. A number that Aloy does not know stays unknown. Use all three in lists and segments.
- **Who matters at a customer.** The tab **Humans** lists the people by their influence. The larger
  **Relationship map** puts each person at their Health and shows how they moved in 30 or 90 days.
- **Promises to customers.** When you write "We'll fix it by Friday.", Aloy records the promise with
  its date and its owner. It is kept when the customer hears back, not when the work is done.
- **Donna's message.** All questions about your customers in one place, the most serious first, also
  access requests, announcements and Memories that wait for a yes. An admin chooses the times, the
  days and what comes in it. You can choose your own times or turn it off. It uses no credits.
- **Calls and private Slack messages.** Upload the transcript of a call, or answer three questions, and
  Aloy finds the warnings and your promises. In Slack, **Send to Donna** and **Add to Aloy** bring in
  one message that you choose. Aloy first says who can read it.
- **Check-ins and renewals.** The owner of an account hears when a check-in or a strategic review is
  due, and 90 days before a renewal decision. An admin sets how often, also for one segment.
- **SLA targets.** Aloy measures the first response, the next response, the follow-up and the
  resolution in your business hours, and warns your team before a target is over.
- **A new issue that is sorted.** Aloy sets the priority, the issue type and the team when the words of
  the customer are clear. Your own choice always wins. An admin confirms the Slack channels for
  triage, alerts and emergencies, and chooses a backup for each teammate.
- **Correct accounts and contacts.** Merge two accounts or two contacts, split an account, set a parent,
  archive an account, mark churn, or erase the data of one person for good. **Records to check** lists
  each sender that Aloy could not match.

### Changed

- **A new customer message opens an issue at once,** or joins the issue of its thread. The pages
  **Needs triage** and **Issue Groups** are gone: an issue can have child issues, and one bulk reply
  goes to all their customers. Conversations that waited before are in **Messages to place**.
- **Search reads the full text of your articles,** also in your customer portal, and shows the passage.
- **An edit in Slack counts.** The issue shows the new text. When the customer takes a sentence back,
  its warning ends.
- **You see who set a value.** A small icon behind it says why, and an admin can limit who changes a
  custom property.
- **The Trash keeps records for 90 days,** not 30 (14 for accounts).

### Fixed

- **Email.** An email that arrives two times shows one time, and one with a very long ID arrives. Your
  answer from your own mailbox is your reply on the issue when the support address is in copy.
- **Slack.** Each channel gets a broadcast one time. The windows and the post of a new issue also work
  in a large workspace.
- **Issues and lists.** An archived issue stays as it is. Long lists open faster, and a day is right
  when the clocks change.
- **Donna.** A session says when an answer was removed. The safety check also reads the subject of an
  issue and the messages behind the brief of an account.

## v0.8.0 — 2026-12-27

One view for every record, clear colours, and Settings you save.

Issues, tasks, projects, feature requests and articles now open in the same full-screen view.
Colour has one meaning in the whole app, and Donna has a panel that stays beside your work.

### Added

- **One focus view for all records.** An issue, a task, a project, a feature request and an
  article open in the same layout: the main fields in the title bar, the list or queue on the
  left, a panel on the right that you can resize, and the actions in the **•••** menu.
- **An archive with no end.** When you remove an issue, Aloy archives it. It leaves the board and
  the lists, keeps its messages and links, and you find it under **Archived**. Time never deletes
  it. Restore it to reply or to add a note. Once a day, Aloy also archives the issues that were
  closed for longer than the time in **Settings › General**: 60 days until you change it.
- **Set your status.** The bottom of the sidebar shows your photo and your status. Choose **Set
  to away** when you leave for a short time; your teammates see it until you choose **Back
  online**. The same menu opens your profile and your notifications.
- **Send us a bug or a wish from the sidebar.** **Report a Bug** and **Request a Feature** open
  our forms, and the book icon opens the documentation in German or English.
- **See who got an email.** A new customer email in an issue shows the addresses it was sent to.
- **Attio in the setup.** You can choose Attio when we ask which CRM you use.

### Changed

- **A customer message brings an issue back to On you, in every channel.** Slack, email and
  forms now work the same way. An answer to a closed issue opens it again, also by email. An
  issue in New or On hold comes back when a teammate already answered it. An automatic reply,
  such as an out-of-office message, moves nothing.
- **Settings change only when you save.** A bar with **Save changes** and **Discard** shows
  while something is not saved, and Aloy asks before you leave the page. This is also true for
  switches, roles, images and Slack channels. You disconnect a tool in the **Danger zone** at
  the end of its page.
- **Colour has one meaning.** It shows a state, the kind of a record or the logo of a tool, and
  a state has the same colour on every page. An account or a person keeps the same colour in
  every list. Article callouts read well in dark mode.
- **Views and filters share one row.** This is the same for issues, accounts, contacts, tasks,
  projects and segments. The new issue card on the board shows the account, the contact, the
  SLA time, the age and the source. Select cards with a checkbox and change them together.
- **The Donna panel stays beside the page.** It never covers your work, and it stays open or
  closed as you left it. Open or hide it with its button or the **]** key.
- **Donna gives a link only when it comes from a source.** Each link and email address comes
  from a conversation, an article or a page that she read. With no source, she leaves it out.
- **Integrations shows each tool as a card** with its logo and its state.
- **Setup says when one workspace is enough.** Use one workspace when the same team looks after
  the same customers.
- **The browser tab shows the Aloy icon without a background,** in black or white for your
  browser.

### Fixed

- **No message gets lost when something goes wrong for a moment.** When Aloy could not store a
  customer's email or Slack message at once, the message could be missing. Aloy now takes it on
  the next try, and it shows once. A broadcast now always shows the newest reply of a person.
- **Customer words stay in your own channels.** When you discuss an issue or a request in Slack,
  Aloy now offers and uses only channels that your company alone can read.
- **An issue that you close has a close time.** An issue closed on the board or in the focus
  view had none, so its resolution time was empty. An older closed issue gets the time of its
  last change.
- **Pick from Slack shows only your own team.** Guests and people of other companies in shared
  channels are no longer in the list, so you do not invite a customer by mistake.
- **A problem on one page no longer empties the app.** The page or panel shows a short message
  with a button to try again, and the rest of Aloy stays usable.
- **A second click on a property closes its list.** Before, the list opened again at once.

## v0.7.7 — 2026-12-17

Pages load without long waits, and Google Group emails are clean.

### Fixed

- **Pages no longer wait 10 seconds when many parts load at once.** Sometimes a
  page in Aloy showed some parts only after 10 seconds, and a customer portal
  page could show an error. Aloy now answers all parts of a page at once.
- **Emails from a Google Group no longer show the group footer.** When your
  support address is a Google Group, each email in Aloy ended with the group's
  "To unsubscribe from this group…" text. Your customers never see this text,
  so Aloy now removes it from new emails.

## v0.7.6 — 2026-12-16

Custom domains are faster to set up.

### Fixed

- **Record 2 of a custom domain shows in about a minute.** After you add a
  custom domain, Aloy now makes the second CNAME record right away, and it
  shows by itself on the page. Before, it could take up to 5 minutes and you
  had to reload the page.

## v0.7.5 — 2026-12-16

A small fix in Workspace settings.

### Fixed

- **Workspace settings show the help center address.** Settings › Workspace ›
  General showed an old address for the Workspace slug. It now shows the
  address of your help center, such as `yourteam.portal.usealoy.com`.

## v0.7.4 — 2026-12-16

Your help center, a public roadmap and support email in Aloy.

Each workspace now has a help center and a public roadmap that your customers can open,
and support email comes into Aloy and goes out from it. The knowledge base and Feature
requests have new pages, and you can upload photos and logos.

### Changed

- **Your help center is live.** Each workspace has a help center at
  `{workspace}.portal.usealoy.com`. It shows your published articles, lets your customers sign
  in and read the articles for customers only, and has a contact form and a feature request
  form. Admins set it up in Settings › Portal: the switch for the whole portal and for each
  part, the logo, the favicon, the fonts, the links and the languages. The fixed texts of the
  help center show in seven languages.
- **Show the help center on your own domain.** An admin can show it on a subdomain of your
  company, for example `help.yourcompany.com`: open Settings › Portal › General and select
  **Manage** next to **Custom domain**, then add the two CNAME records that Aloy shows. Aloy
  shows the status of the domain and its certificate, checks the domain every day, and tells
  the admins by email when it stops working.
- **Choose which contacts can sign in.** Each contact has the property Portal access:
  Enabled, Disabled or Not set. A contact on an account can sign in at once; set Enabled for
  any other contact, or Disabled to stop one. Each change shows on the contact's timeline.
- **A new knowledge base.** Articles show in one table with filters. A teammate can review
  an article before it is published, an article can be Public or Customers only, and
  collections can contain other collections. Donna can draft a translation, and a
  translation shows Outdated when the original changes. Gaps (before: Voids) groups the
  questions that no article answers.
- **A roadmap.** Product has a new Roadmap page: a board with five stages, areas, and the
  feature requests that ask for each item, with their weighted demand and evidence. The
  enabled areas show on your public roadmap, where customers vote and follow items. A move to
  Done ships an item, and Donna drafts an announcement to the customers who asked. You review
  it and send it; nothing goes out by itself.
- **A new Feature requests page.** Each request shows its weighted demand, the accounts and
  the customer messages that show the ask. Link one message of an issue as evidence, merge
  requests, discuss a request with a team in an internal Slack channel, and see possible
  duplicates. The statuses are New, Backlog, In progress, Done and Archived, and a request can
  have an Owner.
- **Support email in Aloy.** Mail between your workspace and your customers has its own
  address, `your-slug@inbox.usealoy.com`. Forward your support address there: each new email
  opens an issue, and your replies go out from Aloy. It does not share a sender with Aloy's
  own email, so a problem with one cannot send the other to spam.
- **Upload photos and logos.** Upload your profile photo, the workspace logo and the
  organization logo. Every upload works the same way: drag, paste or select a file, see the
  accepted types and sizes, and crop a picture where needed. The portal logo and favicon can
  have a dark version.
- **The workspace logo shows everywhere:** in the sidebar, in the workspace menus, in
  Settings and on the organization pages. A workspace with no logo shows its initials.
- **Font previews.** Each font in the portal font menus shows a short sample in that font.
- **Faster pages.** An issue opens with less than half the data it loaded before, the Issues
  list loads about a quarter less, and large lists of accounts and contacts load their
  properties with fewer requests.
- **Expansion is paused.** The Expansion section and the Expansion tab of an account are
  hidden while we improve them. Your Expansion data stays.

### Fixed

- **Email answers stay in their issue.** When a customer answered a reply from your team,
  Aloy could open a new issue. Aloy now finds the issue from the reply address and the
  thread headers.
- **Support email through a Google Group.** When Google sends a customer's email on "via"
  your group, the issue is now on the customer, and your reply goes to them.
- **Workflow replies to email issues** now go to the issue's contact, with "Re:" and the
  issue's subject.
- **Slack Connect channels open issues again.** Aloy now links a channel that you share with
  another company to that company's account, so its messages open issues.
- **Slack channel setup is for your teammates only.** In a shared channel, a person of the
  other company no longer gets the setup card.
- **Knowledge base translations save again** for a new language.
- **Clear in a picker saves again** on the contact and account pages and tables.
- **A paid upgrade stays.** While an upgrade waits for its payment, Change plan refuses a
  new downgrade and says why.
- **The trial recap** shows examples only from the workspaces where you are a teammate.

## v0.7.3 — 2026-12-10

New Support, Tasks, Projects and People pages, and a faster app.

Support, Tasks, Projects and People have a new design. Teammates now have
expertise, working hours and time off, and SLA timers count only your Business
hours. Aloy also opens faster, and many small problems are fixed.

### Changed

- **A new Support section.** Issues use the same page as Accounts and
  Contacts, with a Board and a Table layout in each saved view. Filter, sort,
  group and select issues, change many at once, and undo a delete for a few
  seconds. On the board, group by assignee, priority, account health or
  another property, and drag a card to another row to change it.
- **Columns set the state.** An issue's column (New, On you, On customer,
  On hold, Closed) sets its state. Priority shows as P0 Urgent, P1 High,
  P2 Normal and P3 Low. When you are the first person to answer an unassigned
  issue, it is assigned to you.
- **Focus mode for issues.** An open issue fills the screen, with your queue
  on the left. Press J and K for the next and the previous issue, and Esc to go
  back. Donna is in the right rail, and Reply sends in your name to the channel
  of the open tab. You create and edit issues in the panel on the right.
- **Issue tags, Account labels and Contact labels.** Each has its own list in
  Settings › Tags & labels, with one of eight colours. Question types are now
  called issue types. The tags that were on accounts are removed; your tags
  stay in the Issue tags list.
- **New Tasks and Projects pages.** Tasks and Projects each have a page in the
  sidebar, with numbers (T-12, P-4), the same list as Accounts and Issues, and
  focus mode. Create them in the panel on the right. A task can have subtasks,
  a project groups its tasks by phase, and a due date can have a time.
- **A new People page.** People shows your teammates with their availability,
  role, teams, expertise and local time. Admins make the list of expertise
  areas, and on the Disabled tab they move the open work of a disabled
  teammate to other teammates.
- **Working hours and time off.** Each teammate sets Working hours and time off
  in Settings › Profile › Preferences. The pickers that assign work show who
  is available.
- **Business hours.** Admins set them in Settings › Workspace › General. SLA
  timers now count only Business hours. A new workspace starts with Monday to
  Friday, 09:00 to 17:00.
- **Contacts.** Edit a contact's properties in place, as on an account. A new
  contact has a first name and a last name, saved as you typed them.
- **Aloy loads faster.** The first page downloads about half as much as
  before, and long lists arrive in a much smaller download. When a page cannot
  load, Aloy says so and gives you a Reload button.
- **A reply draft stays.** The text in the reply box of an issue stays when you
  reload the page, until you send it or delete it.
- **Browser tabs name the workspace,** for example "Contacts · Acme Support".
- **Settings.** A settings page scrolls once, the selected tab has the coloured
  line, and a value that you cannot change shows a lock.

### Fixed

- **All issues.** The board, the table, the search and the counts cover every
  issue. Before, a workspace with more than 500 issues saw only the newest 500.
- **Due dates.** The day that you pick as a due date is the day that is saved,
  in every timezone.
- **Failed loads.** When a list does not load, the page says so and offers
  "Try again", not "No tasks yet" or a count of 0.
- **Long names** of accounts, contacts, teams, projects and teammates no longer
  overlap or push buttons out of view.
- **Teams.** You can add a teammate to a team again, and a new team keeps its
  lead as a member.
- **Disabled teammates** can no longer get new tasks, issues, projects or
  accounts. Their current work stays with them until you reassign it.
- **Contact email.** When a retired or deleted contact already has the email,
  Aloy tells you so. A contact's email must be an email address.
- **Workspaces.** A workspace cannot take the name of another workspace in your
  organization, and an account shows only the labels of its own workspace.

## v0.7.2 — 2026-12-01

Small improvements to the login page and the invitation email.

### Changed

- **"What's new in Aloy" lists releases.** The login and sign-up pages show
  one line for each release: its version, its date and a short summary. Select
  a release to read its full notes on the Aloy website.
- **The invitation email shows the Aloy logo.** It showed the name as text.

### Fixed

- The list "What's new in Aloy" no longer shows formatting characters.

## v0.7.1 — 2026-12-01

Corrections to Setup, invitations and new workspaces.

We found them in the first sign-ups on v0.7.0. Aloy email now comes from Aloy.

### Changed

- **Aloy email comes from Aloy.** Invitations, collaborator notices and
  sign-in emails come from `noreply@mail.usealoy.com`, and a reply reaches
  our support team.
- **A new invitation email.** It names who invited you and to what, has one
  button, and says which email address to sign in with.
- **Find your timezone by typing.** In Setup and in Settings, type a city or
  an offset. With no search text, the list shows one city for each usual
  offset.
- **Add people when you create a workspace.** The New workspace panel lists
  the people of your organization; pick them and their role, and they get
  access when the workspace is created.

### Fixed

- The profile step of Setup now names the account you signed in with, and a
  Slack sign-in brings your Slack photo.
- The invitation page has one Continue button and works with every sign-in
  method, not only Google.
- In the New workspace panel, the name field no longer fills the whole panel.
- In Organization › Members, the column headers stay visible while the Invite
  panel is open.

## v0.7.0 — 2026-12-01

Donna, Account Health, Credits and a new sign-up.

Donna now answers in your AI sessions, Account Health shows who matters at each
account, and you can pay for Aloy with Credits. Signing up is new: sign in with
Google, Microsoft or Slack, and after we approve your company, Setup takes you
through your organization, your first workspace and your team.

### Added

- **Donna answers in an AI session.** She reads your workspace (accounts,
  issues, contacts, segments, feature requests and the knowledge base), shows
  what she reads while she works, and lists her sources. She changes nothing
  and sends nothing; a reply to a customer is a draft on the issue. Each
  request shows how long she worked and its Credits (1, 4 or 12). At the cost
  limit of one request she continues as a new action and you can stop her; at
  60 Credits she asks first, and an Admin can lower that number.
- **Memory in four places.** Account Memory, Contact Memory, your own
  preferences for Donna, and Workspace Memory that Admins keep for the whole
  team. Donna reads it and proposes new Memory for you to approve.
- **Help improve Donna.** Under Workspace › General › Donna, an Admin chooses
  if Aloy may use the workspace's data to improve Donna. It is on by default,
  and the data stays in the EU.
- **Account Health.** Set a Health score on each account, or let Aloy
  calculate it from the people you talk to: each Contact's Vibe, Risk and
  Buying role. Scores get labels (Healthy, At risk, Urgent) that you can use
  in Segments, and a "Score changed" workflow trigger.
- **Relationship map.** The Humans tab of an account places each person by
  influence and health, draws who reports to whom and who works together, and
  shows the chemistry. Retire a person who left: they stay on the map for 90
  days and no longer count toward Health.
- **Signals.** Log a call, a meeting or an event that Aloy cannot see on a
  Contact, and read it as Positive, Neutral or Risk.
- **Sign in with Microsoft or Slack.** Besides Google, sign in with a
  Microsoft work or school account or with Slack. Use the same method each
  time. With Microsoft, Aloy may first send you a link to confirm your email.
- **Setup after the approval.** Four steps: your profile, your organization
  (name, timezone, language and Join with a verified domain), your first
  workspace, and invitations for your team. Your 14-day trial starts with
  1,000 Credits when you finish Setup.
- **A Slack channel with the Aloy team for every organization.** Every member
  joins it at any time from **Settings** → **Organization** → **General** →
  **Join on Slack**. Slack emails the invite, and the row shows its status.

### Changed

- **Pay for Aloy with Credits.** **Billing** has a new layout: your balance by
  source and when it expires, your plan with **Change plan**, a Credit history
  you can filter, and your invoices. Every member can subscribe while there is
  no paid plan and buy Extra Credits; owners and organization admins change a
  paid plan. Payment pages open in a new tab. A yearly upgrade gives the
  Credits for the rest of the month at once. Billing shows how to fix a failed
  payment. A refund expires the Credits it paid for, and an open card dispute
  pauses the workspaces until it ends.
- **A new sign-up, log-in and application.** The application is one page and
  asks only for your company name and a few answers. While we review it, join
  the shared Slack channel with our team: Slack emails you the invite, and the
  page shows when you joined. The approval opens Aloy at once.
- **Joining.** After you accept an invitation, you check your profile and Aloy
  opens your workspace. A person in no workspace chooses workspaces and sends
  one request; admins decide each workspace in **Access requests**. Admins can
  invite a person with no workspace, and invite a removed person again.
- **Settings.** Every page groups its settings in trays and has one width. An
  organization admin in no workspace opens the full organization settings.
  **Settings** → **Organization** → **General** shows where your data is
  stored: EU (Frankfurt). The organization name is permanent after Setup.

### Fixed

- Billing shows the prices that the payment page charges.
- Extra Credits on a yearly plan cost the yearly price per Credit.
- A planned downgrade stays when an upgrade is not paid.
- The paused page names an open card dispute.
- Credit history shows refunds and lost disputes as such, not as expired
  Credits.
- The Slack invite on the review page arrives by email, and the page shows its
  status.
- When we approve your company while the review page is open, the page shows
  **Start Setup** at once; before, it could turn dark until you reloaded it.

## v0.6.0 — 2026-11-26

Organizations, a new account page and the Expansion Pipeline.

Your company is now an organization in Aloy that can hold several workspaces
and shares one Credit balance. This release also brings a new account page,
segments that are always current, the Expansion Pipeline, a new Settings and
a clearer layout on every page.

### Added

- **Organizations.** Your company is now an organization that can hold
  several workspaces, for example one for each product. Under **Settings** →
  **Organization**, admins create workspaces, invite people with an
  organization role and access to one or more workspaces, give access, and
  remove people; the owner can transfer ownership. Every member sees the
  workspaces and asks for access to one.
- **Expansion.** Set Potential (0 to 100) and a Sales tandem on an Account.
  The Pipeline shows real Opportunities in a Table and a Board: create and
  edit them, drag a card to change its Stage, Keep or Dismiss what Aloy
  spotted, and Undo every change. An Account's Expansion tab lists its
  Opportunities. Potential has a label (High, Medium or Low) that you can use
  in Segments, and a "Score changed" workflow trigger runs when Potential
  changes. The territory map of the Expansion Overview needs Health, which is
  not available yet, so the Overview shows a placeholder for now.
- **Milestones.** Add a milestone to an account with a date, a category, an
  effect and a note. Milestones show in Memory and on the account's Timeline.
- **Create from the account.** The New menu on an account creates a task, an
  issue, a contact, a milestone, a memory or a callout in a side panel.
- **Segments.** Filter Accounts and Contacts by one or more segments, and add
  selected rows to a static list.
- **Pins.** Pin any page to a new Pinned section of the sidebar. The
  breadcrumb is now a menu to jump to another section or saved view.

### Changed

- **One Credit balance.** All workspaces of your organization spend from one
  Credit balance. **Settings** → **Organization** → **Billing** shows the
  balance, when each group of Credits expires, and the usage of each
  workspace and teammate. Owners and organization admins with no workspace
  can open Billing too.
- **Sign up as an organization.** The signup asks for your organization name
  and your first workspace name, and whether colleagues with your email
  domain join automatically. Once your organization is active, a colleague
  who signs in with that domain joins with no workspace access and asks for
  it.
- **Your workspace is in the web address,** for example
  `app.usealoy.com/acme/home`. Old links still work. With more than one
  workspace, the name at the top of the sidebar switches between them.
- **A new account page** with seven tabs: Overview, Timeline, Issues, Tasks,
  Requests, Memory and Humans. Edit any property from the list on the right.
  Old links to the earlier tabs open the new tab.
- **Contacts get the same grid as Accounts,** with saved views, filters,
  sort, grouping, inline editing and a selection bar. New accounts and
  contacts open in a side panel.
- **Segments are always current.** A dynamic segment shows who matches at the
  moment you open it, can hold accounts or contacts, and can match dates
  relative to today. A segment opens as a members table, and the Segments
  page shows a list with a preview. Account and Contact lists load several
  times faster in a large workspace.
- **Dynamic segments no longer have hand-made exceptions.** Existing
  additions and exclusions made by hand are removed with this release. To
  keep a fixed group, use a static list, or freeze a dynamic segment.
- **A new Settings** with its own sidebar: Organization, Workspace,
  Connections, AI & agents and Personal, and a search. Slack, email and forms
  are in **Connections** → **Channels**: Aloy reads a new Slack channel only
  after you pick its type. Question types are in **Workspace** → **Tags &
  labels**, auto-archive in **Workspace** → **General**. A form can be a
  feature request form. Old settings links open the new pages.
- **AI work is organized in sessions.** A session has its own page, can be
  linked to accounts, issues and other objects with "@", and can be archived
  and restored. Donna does not answer yet.
- **A clearer layout.** The navigation, the page and the AI work panel are
  separate panels; every page has the same header, tabs and cards; text is
  one size larger; small grey text and control edges are easier to read.
  Dialogs, menus, controls and notices work the same way everywhere, also
  with the keyboard.
- **Words.** A person in your workspace is a "teammate"; "agent" now means
  only an AI worker. The "Brain" of an account or contact is now "Memory".
- **Knowledge base and smaller changes.** Create and edit a collection in the
  side panel, undo a delete for a few seconds, and pin the Knowledge base
  pages. A new automation rule asks for a filter instead of matching
  everything.

### Fixed

- "View in Aloy" in a Slack message opens the issue in the correct workspace;
  resending an invitation works; Aloy tells you when it could not send an
  invitation email; saved issue filters are kept for each workspace.
- In **Channels** → **Email**, **Send one for me** verifies the support
  address, and removing the default support address keeps the sender format
  and the signature.
- A workspace activated after July 2026 now has its five default Issues board
  columns.
- Result and failure notices show on every page.
- Browser tabs use one title pattern ("Issues — Aloy") and say Aloy, in
  English; the Slack connection page and several older pages are in English.

## v0.5.0 — 2026-11-26

A new workspace layout, and properties for your records.

This release brings a new workspace layout and one word for the values that
describe your records: property. Accounts and Contacts now show only the
properties Aloy needs, and workflows can react to any Account property.

### Added

- You can share an Accounts view with only yourself, the whole workspace or
  selected teams, and give it an icon. When you change a shared view without
  saving it, the change stays yours until you save or discard it.
- The Contacts list sorts and filters on the properties your workspace
  created, with the same choices as the built-in properties: text, numbers,
  dates, yes/no and option lists. Empty values sort last.
- A workflow can start when any Account property changes, and you can limit it
  to one property. Workflow conditions can also check the properties your
  workspace created.
- A Contact's details show its Slack user ID, so you can see why Aloy linked a
  Slack message to that person. Partner now shows with an Account's name and
  domain.

### Changed

- Aloy has a new layout: a left sidebar that you can dock or hide, a Home
  page, and a right panel that shows the AI work in progress. The Accounts page
  is now a spreadsheet grid that you can edit with the keyboard, with filters,
  sorting, grouping, a choice of shown properties and a calculation row.
- Aloy uses one word for the values that describe an Account, Contact or
  Issue: property. Menus, settings and messages that said "field" now say
  "property". Nothing else changes.
- Accounts no longer show status, type, industry, MRR, ARR, contract value,
  contract dates or auto-renew, and Contacts no longer show phone, Slack email,
  LinkedIn, timezone, role or influence. Create your own properties for any of
  these that your team uses. A new Account asks only for what Aloy needs.
- The "MRR changed" workflow trigger, MRR conditions, the MRR and contract
  workflow presets, and the total MRR on Segments are gone. Use a property of
  your own and the new "Account property changed" trigger instead.

### Fixed

- Decimal, date and date-and-time values of your own properties now save, the
  Accounts grid shows your own property values, and Segment rules on
  multi-select properties now find the right Accounts. The Account overview
  shows the correct number of open issues.

## v0.4.0 — 2026-10-06

A simpler way to authorize Aloy in Slack.

Aloy asks for its full set of Slack app permissions one time. Administrators
can renew that authorization without disconnecting.

### Added

- Workspace administrators can reauthorize Aloy for the connected Slack
  workspace from Connected Services. A canceled or incomplete reauthorization
  keeps the existing connection and its channels.

### Changed

- Connecting Slack now asks a Slack administrator to approve a broader set of
  app permissions. Slack shows the complete list before approval.
- Reauthorization works only for the Slack workspace that is already
  connected. To connect a different Slack workspace, disconnect first.
