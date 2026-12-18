# ClassContext

**Connect your D2L Brightspace classes to ChatGPT, Claude, Gemini, or NotebookLM in one click—with no built-in AI wrapper.**

[![Website](https://img.shields.io/badge/Website-classcontext.me-204ed1)](https://classcontext.me)
[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-Install_Extension-159661)](https://chromewebstore.google.com/detail/classcontext/jignncogdconnchbpdkjnbiiamleeiob)

ClassContext is a pure-code Chrome extension with no built-in AI wrapper that reads your D2L Brightspace courses across school portals, strips page clutter conservatively, extracts deadlines, and syncs clean, updated course context to your own Google Drive or local folder for ChatGPT, Claude, Gemini, NotebookLM, or any AI.

---

## Why ClassContext?

- **Pure-Code — No Built-In AI Wrapper:** Keep using ChatGPT, Claude, Gemini, NotebookLM, Perplexity, or Google AI Studio without paying for another AI chat interface or uploading coursework to a third-party AI vendor.
- **Living Updates & Rubric Diffs:** Tracks chronological updates by actual portal upload time and generates line-by-line diffs when professors edit syllabi or grading rubrics mid-semester.
- **STEM PDF Preservation:** Keeps equation-heavy, handwritten, and diagram-rich PDFs intact instead of mangling formulas into broken plain text.
- **Deadlines Hub & Live Calendar:** Aggregates all Brightspace due dates across courses in one view, with `.ics` download and optional Live Calendar subscription.
- **1-Click Setup, Any Device:** Install in Chrome on desktop (no terminal, Python/Node MCP servers, or API keys). Synced Living Google Docs stay updated on your laptop, phone, and iPad.

---

## Supported LMS Portals

ClassContext currently focuses exclusively on **D2L Brightspace** and auto-detects custom university Brightspace domains, including:

- **Avenue to Learn** (McMaster University)
- **LEARN** (University of Waterloo)
- **OWL Brightspace** (Western University)
- **CourseLink** (University of Guelph)
- **onQ** (Queen's University)
- **Brightspace** (Carleton University, University of Ottawa, Toronto Metropolitan University, Dalhousie University, NYU, Purdue University, Vanderbilt University, SUNY, University of Arizona, and any other D2L Brightspace portal)

*Note: Canvas, Blackboard, and Moodle are not yet natively supported in the current build (`v0.5.23`).*

---

## Privacy & Academic Integrity

- **Local-First Processing:** All course files, slides, announcements, and notes are processed directly inside Chrome (IndexedDB / Chrome extension storage). Zero central servers store student coursework or grades.
- **Restricted Google Drive Scope (`drive.file`):** Can only create and update files inside its own `ClassContext` folder. Local folder / `.zip` export is also supported.
- **Strictly Read-Only:** Never submits coursework, alters grades, or injects UI onto university pages.
- **Automatic Exam Shut-Off:** Automatically pauses all background syncing and caption watchers whenever any Brightspace quiz, exam, test, survey, or assessment tab is open.

---

## Pricing

- **Current Status:** **Free Beta** — free to install and use now.
- **Free Tier (Ongoing):** Deadlines hub across every course + 1 course synced free.
- **Regular Planned Pricing (Post-Beta, Frequently On Sale):** **$9.99/term** or **$14.99/year** for unlimited courses and automatic background sync.

---

## Links & Documentation

- **Website:** https://classcontext.me
- **Chrome Web Store:** https://chromewebstore.google.com/detail/classcontext/jignncogdconnchbpdkjnbiiamleeiob
- **How to Connect AI to Your Classes:** https://classcontext.me/guides/connect-ai-to-your-classes
- **Brightspace (D2L) to AI Guide:** https://classcontext.me/guides/connect-brightspace-d2l-to-ai
- **ClassContext vs. Manual Uploads & AI Wrappers:** https://classcontext.me/guides/classcontext-vs-manual-uploads-and-ai-wrappers
- **Technical Documentation:** https://classcontext.me/docs
- **Changelog:** https://classcontext.me/changelog
- **Privacy Policy:** https://classcontext.me/privacy
- **Support / Bug Reports:** Open an issue in this repo or email `support@classcontext.me`

*Independent study tool. No affiliation with D2L or your school.*
