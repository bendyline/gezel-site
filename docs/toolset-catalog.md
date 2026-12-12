# Add-on toolsets and connectors

Every crew member starts with the built-in tool groups that fit their role, described in [Tools and toolsets](https://gezel.com/docs/tools-and-toolsets/). This page lists what you can add on top.

## Add-on toolsets

Extra tools from Gezel’s own catalog. Add one to a crew member from their Toolsets tab.

| Toolset | What it does |
| --- | --- |
| DocBlocks Documents | Create real documents and rendered media from markdown — Word (DOCX), PowerPoint (PPTX), PDF, Excel (XLSX), EPUB, HTML, MP4, animated GIF, and dashboard PNG images — via the DocBlocks MCP server. |
| GitHub | Browse and act on GitHub repositories, issues, and pull requests via the official @modelcontextprotocol/server-github MCP server. |

## Connectors

Connectors copy data from outside services, such as mail, calendars and issue trackers, into a project as searchable files. Gezel works on that local copy, never on the live account.

| Connector | What it brings in |
| --- | --- |
| Airtable Records | Mirror an Airtable table into a searchable corpus — one file per record — via the Airtable API, hosted off-platform through a vendored Prismatic component. |
| Azure Monitor Logs | Mirror a Log Analytics workspace table — request logs, diagnostics, app telemetry — into a queryable data table. |
| Bluesky Posts | Keep a searchable copy of your Bluesky presence: your posts with their likes and reposts, mentions and replies from others, and a daily follower count. |
| Email (IMAP) | Sync any IMAP mailbox into a searchable corpus of messages: recent mail at first sync, then every new message. |
| GitHub Issues | Mirror recent issues from one GitHub repository into searchable project files. |
| GitHub Pull Request Reviews | Post a finished pull request review to its pull request: a summary comment, replaced when the pull request is reviewed again, and its findings as comments on the lines they cite, with suggested changes the author can apply. |
| GitHub Pull Requests | Mirror a project's open pull requests into local files: a summary, one file per changed file with its patch, and the complete unified diff. |
| GitHub Releases | Mirror GitHub release notes and uploaded release assets into local project files. |
| GitHub Wiki | Mirror a repository's wiki pages into searchable project files. |
| Gmail | Sync a Gmail mailbox into a searchable corpus of messages: recent mail at first sync, then every new message. |
| Google Calendar | Mirror Google Calendar events into a normalized, searchable corpus (OAuth). |
| Google Drive Files | Keep a local, searchable copy of the Google Drive folders you choose: Docs, Sheets, and Slides as readable text, text files inline, and PDFs, Office files, and images saved alongside up to a size limit. |
| Instagram Media | Keep a searchable copy of your Instagram presence: your posts, reels, and carousels with captions, links, like and comment counts and a daily engagement history, plus a daily follower count. |
| JSON Rows over HTTP | Mirror rows from any JSON or NDJSON HTTP endpoint into a queryable data table. |
| Linear Issues | Mirror recent Linear issues into a searchable corpus via Linear's MCP server. |
| LinkedIn Posts | Publish to LinkedIn from Gezel: your crew drafts posts in your voice and, once you allow publishing, posts them while working on something you asked for. |
| Microsoft 365 Mail | Sync a Microsoft 365 (work/school) mailbox into a searchable corpus of messages: recent mail at first sync, then every new message. |
| OneDrive Files | Keep a local, searchable copy of a folder in your OneDrive (personal, work, or school): text files inline, and Word, Excel, PowerPoint, PDF, and image files saved alongside up to a size limit. |
| Outlook Calendar | Mirror Outlook calendars — Microsoft 365 work or school, or personal Outlook.com — into a normalized, searchable corpus of events (OAuth). |
| Outlook.com Mail | Sync a personal Outlook.com mailbox into a searchable corpus of messages: recent mail at first sync, then every new message. |
| RSS and Atom Feeds | Follow blogs, news sites, podcasts and newsletters through their RSS, Atom or JSON feeds. |
| SharePoint Files | Keep a local, searchable copy of a SharePoint document library, or one folder in it: text files inline, and Word, Excel, PowerPoint, PDF, and image files saved alongside up to a size limit. |
| Webcam | Watch a room with a webcam or a computer's built-in camera. |
| Websites | Keep an offline copy of web pages you follow: what each page says, a few screenshots of how it looked, and what changed since last time. |
| X Posts | Keep a searchable copy of your X (Twitter) presence: your posts with their like, repost, and view counts and a daily engagement history, optional mentions, and a daily follower count. |
| YouTube Videos | Keep a searchable copy of the videos on YouTube channels you run or follow: titles, descriptions, tags, length and view counts, one file per video. |

## Community servers

Gezel’s toolset browser also lists about 23,900 MCP servers from the public community registry, marked **Community**. They are third-party projects, so review one before you add it. You can also bring your own: see [Custom MCP toolsets](https://gezel.com/docs/tools-and-toolsets/#custom-mcp-toolsets).
