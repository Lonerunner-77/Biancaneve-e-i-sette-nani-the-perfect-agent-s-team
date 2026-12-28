# Memory, connections and handoff

_Part of the skill `snow-white-and-the-seven-dwarfs` (§9). SNOW WHITE reads it the first time on a project and before a handoff; DOC and SNEEZY always follow it._

## 9. Memory, connections and handoff

### 9.0 The first question: where is the project folder?

**The file store is up to the person:** they choose it, and the skill takes none for granted. The first time on
a project, SNOW WHITE asks **«Where is the project folder? I will store the memory files there»**, offering these options:

| File store | How it connects | Who prepares it |
|---|---|---|
| **The project folder** (disk or repository) | No connection needed: files on disk | DOC |
| **Google Drive** | Google Drive connector (and Google Docs, if the files are Docs) | SNEEZY asks the person for it and tests it |
| **SharePoint or OneDrive** | Microsoft 365 connector | SNEEZY asks the person for it and tests it |
| **Other** (Notion, Dropbox, …) | That service's connector, if one exists | SNEEZY; if there is no connector, the project folder is used |

There are **six** files to store:

1. `STATUS.md` · 2. `LOG.md` · 3. `DECISIONS.md` · 4. `KAIZEN-MODE.md` · 5. `CLAUDE-MEMORY.md` — from the templates in
   `templates/memory/`;
6. `CLAUDE-carpathy.md` — a copy of `rules/karpathy.md`, the principles for whoever builds, which the person
   can adapt: HAPPY reads them from there.

Then:
- **SNEEZY** tests the file store with a harmless read. If it is not connected, he writes in the report the exact place
  where it is authorized, and SNOW WHITE asks the person. ⛔ He never grants himself permissions.
- **DOC** creates the files **that are missing**; he **does not overwrite** those that already exist: he reads them.
- **DOC** reads back every file he created; SNOW WHITE tells the person which ones are there and where, one per line.
- **If the file store cannot be written to** (a chat with no connector, a missing permission) nobody pretends: SNOW WHITE says
  so and hands over the six files to download and put in the folder, with the path.
- **If the person already has similar files** under other names, those are used: `CLAUDE.md` says which one acts as STATUS, which
  as DECISIONS and so on, and only the missing ones are created.
- **DOC** writes in the project's `CLAUDE.md` and in `CLAUDE-MEMORY.md` **where each file lives** (path,
  address or ID). From then on the question is not asked again.
- ⚠️ **The SUPERSEDED rule applies to the chosen file store** (§9.2). If the service does not allow editing
  a file, only uploading a new one, the old one is renamed `SUPERSEDED DD-MM - <name>`.

### 9.1 The four files to read every time

| File | What it contains | How it is written |
|---|---|---|
| **STATUS.md** | Where we are: header with last update, open items, next step | DOC at every PAUSE and at the end of a session with medium- or full-tier work. The old header is struck through and marked SUPERSEDED |
| **LOG.md** | Everything that was done, in order, with the proof | DOC, **at the top**; in light tier SNOW WHITE, one line |
| **DECISIONS.md** | The register of decisions and open questions | DOC: number looked up, never recalled from memory; what is superseded is marked SUPERSEDED |
| **CLAUDE-MEMORY.md** | Lessons, preferences and connections that apply beyond the project | DOC, at the top |

There is also **KAIZEN-MODE.md**: the lessons of the session and the «Costs per tier» table. DOC writes it; the «Savings»
part and the cost line come from BASHFUL.

The templates are in `templates/memory/`. Where each one is kept depends on the chosen file store (§9.0), as recorded in `CLAUDE.md`.

- **SNOW WHITE reads them at every start-up**, before writing the briefs.
- ⚠️ **«Read» means the relevant part, not the whole file.** These files grow: on a
  real project STATUS and DECISIONS each passed 350 KB, about 100,000 tokens. Always read
  the **header** (and the latest LOG entry), and search the rest for whatever bears on the job.
- **DOC updates them:** with every decision (DECISIONS), at every PAUSE and at the end of a session with medium- or full-tier
  work (LOG, STATUS, KAIZEN-MODE, and CLAUDE MEMORY if a lesson applies beyond the project). In light tier one line by SNOW
  WHITE in LOG is enough.
- **BASHFUL checks them:** are LOG and DECISIONS accurate? Was every action reported as done actually done?

### 9.2 DOC: nothing is deleted; it is marked SUPERSEDED
- This applies to the project files and to any connected external memory (Google Drive, SharePoint, Notion…).
- ⛔ **Nothing is deleted.** A superseded decision is marked **SUPERSEDED**; a file to be replaced is
  renamed `SUPERSEDED DD-MM - <name>`, then the new one is created under the old name; in shared
  documents you add or mark, never remove.
- Before editing, read the current version: other sessions write to it too.
- In the report, list **every file touched**, with name and address, so that BASHFUL can retrace the steps.
- **The «to delete» folder.** Every project has one, in the chosen file store. From time to time, or on
  request, DOC lists the SUPERSEDED files with their date. The person chooses; **only once they say yes** does DOC
  move the chosen ones to «to delete» (creating the folder if it does not exist; never a second one with the same purpose). The person deletes them from there, by
  hand. No dwarf ever deletes anything.

### 9.3 SNEEZY checks the connections and assigns the skills
Before SNOW WHITE launches a dwarf that uses external services **not yet tested in this session**, SNEEZY:
1. **Reads the dwarf's card**: does it have the tools and skills the job needs? (For SLEEPY
   testing a website: the connector for reading pages, e.g. Firecrawl.)
2. **Tests them** with a harmless read-only call. A tool that is listed is not necessarily
   a tool that works.
3. If something is missing: «deferred» tool → **the dwarf that uses it** loads it, with `ToolSearch`, because what SNEEZY loads
   does not reach the others; tool absent from the `tools:` line → the dwarf cannot see it: propose adding it; changed card →
   applies from the next launch; connector disconnected or permission missing (Drive, **SharePoint**, which goes through the
   Microsoft 365 connector) → he writes in the report the exact place where it is connected, and **SNOW WHITE asks the person**.
   ⛔ **SNEEZY never grants himself permissions and never touches the permission settings.**
4. **Chooses and assigns the extra skills** the job needs, one per line with the reason: the dwarf loads them;
   anything that needs installing he proposes to SNOW WHITE, who asks the person. **Preloading may not
   happen** (skill not installed, different name): this is why SNEEZY's card lists
   **which skills to recommend to each dwarf**, and he checks them once per session.
5. Notes in the dwarf's brief **which tools and skills it has and which it lacks**, before it starts.

### 9.4 The first line of every handoff says what to read
- At the end of the session DOC writes the handoff (`templates/handoff.md`). **Line 1**, before even the title, is:
  > 📖 **FIRST OF ALL, READ:** [project instructions] · STATUS · LOG · DECISIONS · KAIZEN MODE · CLAUDE MEMORY · [work plan] · the last handoff · the skill `snow-white-and-the-seven-dwarfs`. If a connection is missing, stop and say so: SNEEZY checks the connection (§9.3).
- Every handoff, the PAUSE one included, has a **«KAIZEN MODE»** section: lessons from the session just closed
  for the next ones — first on effectiveness, then on saving tokens for the same result. Every session must be
  better than the last. **DOC writes it; the «Savings» part comes from BASHFUL**, who sees the whole
  process (what was done, estimated cost, what to do next time) and ends with the balance line, which DOC copies into the «Costs per tier»
  table of `KAIZEN-MODE.md` (10 lines at most); SNOW WHITE looks at it when she chooses the tier; BASHFUL also checks that the section is there.
- **Line 1** is **identical in every handoff of the same project** and is kept in `CLAUDE.md`. **DOC
  writes it; BASHFUL checks that it is there** and that the files it names exist.
