# ResumeForge AI — Single-File AI Resume Builder

**ResumeForge AI** is a modern, SaaS-style AI Resume Builder, ATS Compatibility Checker, Job Description Matcher, and Career Assistant delivered entirely inside **one standalone HTML file** (`index.html`). All HTML markup, CSS (`<style>`), JavaScript application logic, resume templates, writing tools, and PDF export run directly in the browser with no build tools or backend required.

---

## Features

- **Modern SaaS Dashboard (`My Resumes`)**:
  - Create multiple resume versions from **Fresher / Graduate**, **Experienced Pro**, **Career Switcher**, or **Blank** starter presets.
  - Rename, duplicate (for tailored applications), delete, and import/export portable JSON backups.
  - Persistent saving in browser `localStorage` (with automatic migration from legacy `resumeforge.data.v1` data).
- **Complete Resume Editor & Live Preview**:
  - Edit Personal Info (with optional photo upload, portfolio, LinkedIn, GitHub), Professional Summary, Technical & Soft Skills, Work Experience, Projects (with clickable GitHub/Demo links), Education, Certifications, and Achievements.
  - Real-time side-by-side preview on desktop and dedicated Editor/Preview toggle on mobile.
  - **Dark & Light Themes** persisted across sessions.
- **5 Professional Resume Templates**:
  - **Modern** — Clean minimal layout with project cards and fresher-first ordering.
  - **Minimal** — Typography-first layout with generous whitespace and hairline dividers.
  - **Professional** — Executive serif layout (`Playfair Display` + `Inter`).
  - **Creative** — Two-column colored sidebar with avatar and timeline.
  - **ATS-Friendly** — Single-column, photo-free, high-contrast layout optimized for Applicant Tracking Systems.
- **AI Writing & Grammar Tools**:
  - Grounded Professional Summary generator (uses only verified resume fields).
  - Weak-to-strong action-verb bullet improver for Experience and Project descriptions.
  - Grammar, first-person pronoun, passive phrasing, and typo checker.
  - Technical & soft skill suggestions extracted from your profile.
- **ATS Compatibility Checker**:
  - Transparent `0–100` score broken down across 6 weighted categories (Contact Completeness 20, Professional Summary 15, Skills Coverage 15, Experience & Projects 25, Education 10, Action Verbs & Metrics 15).
  - Detects missing sections, layout/photo warnings, readability improvements, and missing keywords.
  - Generates a clean ATS Plain-Text version for inspection and copying.
- **Job Description Matcher & Career Assistant**:
  - Paste a target job description to view keyword overlap percentage, matched skills, missing keywords, and create a tailored copy.
  - Career-stage guidance, project description enhancement tips, suitable role suggestions, and interview questions grounded in your actual resume.
- **PDF Download, Print & Share**:
  - Multi-page A4 PDF export (`jsPDF` + `html2canvas`), clean `@media print` support, ATS text copy, and Unicode-safe `#share=` URL links.

---

## Technologies Used

- **Core**: HTML5, CSS3 (`<style>`), JavaScript (ES6+)
- **UI & Styling (CDN)**: React 18 (UMD), Babel Standalone 7 (classic JSX runtime), Tailwind CSS CDN, Google Fonts (`Inter`, `Playfair Display`)
- **PDF Export (CDN)**: `jsPDF` (`2.5.1`) and `html2canvas` (`1.4.1`)
- **Storage**: Browser `localStorage`

---

## How to Open and Run the Project

### Option 1: Open Directly in Any Browser
1. Double-click `index.html` (or drag it into Chrome, Edge, Firefox, or Safari).
2. The application runs immediately via `file://` with no installation or server needed.

### Option 2: Run with a Local Static Server (Optional)
```bash
python -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

---

## How to Use the Resume Builder

1. **Manage Versions (`My Resumes`)**: Start a new resume from a **Fresher**, **Experienced**, **Career Switcher**, or **Blank** template, or import an existing JSON resume.
2. **Edit & Preview (`Editor & Preview`)**:
   - Select a visual template (**Modern**, **Minimal**, **Professional**, **Creative**, or **ATS-Friendly**) and Career Profile.
   - Fill in your personal info, summary, technical/soft skills, experience, projects, education, certifications, and achievements.
   - Use **AI Generate Summary** or **Improve Bullets** / **Improve** to polish wording while preserving factual accuracy.
3. **Optimize (`AI & ATS Studio`)**:
   - Check **ATS Checker** for your `0–100` score breakdown, missing sections, and ATS plain-text output.
   - Paste a job posting in **Job Description Match** to inspect matched vs. missing keywords and generate a tailored resume copy.
   - Open **Career Assistant** for role suggestions and interview preparation questions.
4. **Export**: Click **PDF** to download a formatted A4 PDF, **Print** to print/save via your browser, or **Copy** to copy ATS plain text.

---

## AI Functionality and API Requirements

- **Built-In Local Engine (No API Key Required)**:
  - All summary generation, action-verb rewriting, grammar/typo checks, ATS scoring, keyword extraction, job description matching, role recommendations, and interview question generation inside `index.html` run deterministically using local NLP/rule-based JavaScript in the browser.
  - Because no secret API keys are embedded in browser JavaScript, your resume data never leaves your device.
- **Features Requiring an External AI API (Not Bundled)**:
  - Open-ended, free-form generative LLM rewriting (e.g., OpenAI GPT or Google Gemini responses) requires an external AI API and a secure backend proxy to protect secret API keys. Since this project is strictly a standalone single-file HTML frontend, no external API keys or backend proxies are included.

---

## Project Limitations

- **Internet Required for CDN Libraries**: Tailwind CSS, React 18, Babel 7, Google Fonts, `jsPDF`, and `html2canvas` load from public CDNs on initial page load.
- **Browser-Scoped Storage**: Resumes are saved in `localStorage` per browser/origin. Clearing browser site data removes local drafts unless exported via **Export Active** (JSON).
- **No `.docx` Export**: Supports PDF, Print, ATS Plain Text, and JSON exports; Word `.docx` generation is not included.
- **Manual Job Description Input**: Job descriptions must be pasted manually; automated job-board scraping is not supported.

---

## Future Improvements

- Optional `.docx` export support.
- Drag-and-drop reordering for experience, project, and education entries.
- Offline-bundled fallback builds for environments without internet access to CDNs.
