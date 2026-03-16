# Metal Sole Shares

This repository is the companion share space for the [Metal Sole YouTube channel](https://www.youtube.com/@MetalSole). It stores prompts, documents, scripts, and other artifacts referenced in videos that don't have a natural home elsewhere.

## Repository Structure

```
metal_sole_shares/
├── README.md              ← Top-level repo README (links to channel, lists projects)
├── INSTRUCTIONS.md        ← This file — operating instructions and workflows
├── CLAUDE.md / AGENTS.md / GEMINI.md  ← Redirects to INSTRUCTIONS.md
└── projects/
    └── YYYY-MM-DD__short-description/
        ├── README.md      ← Links back to the YouTube video
        └── ...            ← Shared files for that video
```

## Defaults

- Keep it simple. This is a shares repo, not a software project.
- Each video's shared files live in their own folder under `projects/`.
- Avoid broad rewrites unless explicitly asked; incremental changes are preferred.
- Keep secrets out of the repo.

---

## Capture Intent, Not Just Deliverables

When the user asks for something, two things are happening:

1. **The deliverable** — the artifact being requested
2. **The intent** — the concerns, constraints, tensions, and reasoning that shape *how* and *why* it should be built

**Do not let intent evaporate.** Intent is metadata that must be stored alongside the work, not consumed once and discarded.

- Future iterations need access to the full thinking
- Related work shares the same concerns and constraints
- The nuance IS the value — without it, future work loses critical context

When the user shares intent while requesting work, capture it in a context or notes file alongside the artifact. If you sense you're missing intent, ask — or note the gap.

---

## Preserve Nuance

**Do not over-summarize.** When capturing information:

- Keep the user's exact phrasing where it carries meaning
- Do not round nuanced positions into clean categories
- When in doubt, quote directly rather than paraphrase
- If something is "just short of a hard requirement" — say that, don't simplify to "requirement" or "preference"

---

## File Naming Conventions

Use a **TYPE prefix** in uppercase at the start of filenames so files of the same kind sort together:

```
PROMPT_campaign_brief.md
SCRIPT_intro_sequence.md
NOTES_stakeholder_feedback.md
OUTLINE_video_structure.md
DRAFT_announcement_letter.md
```

The prefix describes what the file *is*, not its topic. Choose a clear, short type name that fits the content.

### Versioning

For **minor edits** (typos, small tweaks, additions), edit the file in place.

For **major revisions** (rewrites, new direction, structural changes), create a new version:

```
SCRIPT_intro_sequence_v01.md
SCRIPT_intro_sequence_v02.md
```

This preserves the ability to compare or revert without relying on git history alone.

---

## Workflow: Creating a New Project Folder

When asked to create a new share for a video:

1. **Create the folder** under `projects/` using the naming convention: `YYYY-MM-DD__short-description`
   - The date (YMD) prefix is important for sorting and identification.
   - The short description should be a kebab-case slug derived from the video topic.

2. **Add the shared files** using the file naming conventions described above (TYPE prefix, versioning).

3. **Download the video thumbnail** into `resources/` as `thumb__{VIDEO_ID}.jpg`:
   ```
   curl -sL -o resources/thumb__{VIDEO_ID}.jpg "https://img.youtube.com/vi/{VIDEO_ID}/maxresdefault.jpg"
   ```

4. **Create a README.md** inside the project folder using this template:

   ```markdown
   # {Exact Video Title}

   [![Video Thumbnail](../../resources/thumb__{VIDEO_ID}.jpg)](https://www.youtube.com/watch?v={VIDEO_ID})

   **Watch the video:** [https://www.youtube.com/watch?v={VIDEO_ID}](https://www.youtube.com/watch?v={VIDEO_ID})

   ---

   The following files are shared in support of this video:

   - **[FILENAME.md](FILENAME.md)** — Short description of what this file is and why it exists.
   ```

   Key rules for the project README:
   - The thumbnail **must be an image link** — note the `!` prefix: `[![alt](image)](url)`. Without the `!` it renders as a text link, not an image.
   - The image path **must point to the local file** in `../../resources/thumb__{VIDEO_ID}.jpg`, not a YouTube URL.
   - File names in the listing **must be links** to the actual files (relative paths).
   - Keep descriptions concise but meaningful — capture what the file is and why it matters, not just what it contains.

5. **Update the top-level README.md** — Add a row to the Projects table with the date, folder link, and video link.

## Workflow: Cross-Linking a Video After the Fact

When asked to link a project folder to a specific video (e.g., "update the README with a link to the video"):

1. **Use browser tools** to visit [youtube.com/@MetalSole/videos](https://www.youtube.com/@MetalSole/videos) and find the matching video.
2. **Get the video ID** from the URL (`/watch?v={VIDEO_ID}`).
3. **Create or update the project README.md** using the template above.
4. **Update the top-level README.md** Projects table.

## Workflow: Update README Resources

When asked to "update the README resources" or "update the READMEs":

1. **Scan `projects/`** for all project folders. For each one, check that:
   - A `README.md` exists and follows the template above.
   - All files in the folder (excluding `README.md`) are listed in the README with **linked filenames** and descriptions.
   - The video thumbnail exists in `resources/` as `thumb__{VIDEO_ID}.jpg`.

2. **Update any project READMEs** that are missing files, have broken links, or don't match the template.

3. **Rebuild the top-level README.md Projects table** from the current state of `projects/`:
   - One row per project folder, sorted by date (newest first).
   - Each row has: date, linked folder name, linked video title.
   - Remove rows for projects that no longer exist.

## Resources Folder

The `resources/` folder at the repo root stores images used by markdown files:

- **`channel_banner.jpg`** — YouTube channel banner, used in the top-level README
- **`channel_avatar.jpg`** — YouTube channel avatar
- **`thumb__{VIDEO_ID}.jpg`** — Video thumbnails, named by YouTube video ID (double underscore to match project folder convention)

When adding a new video, always download the thumbnail locally rather than hotlinking YouTube URLs. This ensures images render reliably and the repo is self-contained.

## YouTube Channel Reference

- **Channel URL:** [youtube.com/@MetalSole](https://www.youtube.com/@MetalSole)
- **Channel name:** Matt Maher
- **Video thumbnail pattern:** `https://img.youtube.com/vi/{VIDEO_ID}/maxresdefault.jpg`
- **Video link pattern:** `https://www.youtube.com/watch?v={VIDEO_ID}`

---

## Long-Term Memory

Keep durable project memory in this file, not in `CLAUDE.md`, `AGENTS.md`, or `GEMINI.md`.

- Use this section for decisions, non-obvious constraints, stable preferences, and important context worth carrying forward.
- Prefer appending dated bullets so future runs can track why decisions were made.
- Keep temporary task notes in normal working docs; only keep long-lived context here.
