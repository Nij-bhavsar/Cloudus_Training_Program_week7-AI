# Task 1: three vague prompts

## 1. Fix the Delete Button in Fresher Hub.

### Vague prompt
> My delete button is not working, fix it in fresher hub.

### Professional prompt
> **Goal:** Fix the delete button for daily updates in Fresher Hub.
>
> **Context:** When a user clicks Delete on a daily-update notice, that notice should be removed from the displayed list and from `db.json`.
>
> **Constraints:**
> - Use the existing plain JavaScript and `fetch` approach.
> - Do not install packages.
> - Do not change the HTML structure or `db.json` format.
> - Keep the existing UI and other functionality unchanged.
> - Remove the item from the page without refreshing the whole page.
>
> **Output:** Briefly explain the cause, then show only the function(s) that need to change, with the corrected code.
>
> **Done when:** The selected notice disappears immediately and is also deleted from the stored data.

### What changed in the answer
- The vague prompt did not identify which delete button, which data should be deleted, or what should happen after deletion.
- The rewritten prompt identified the daily-update notice, the visible list, `db.json`, the existing JavaScript/fetch approach, and the restrictions.
- This made the intended behavior and boundaries clearer. The answer discussed refreshing data and updating the UI, but it assumed a working backend `DELETE` endpoint. That assumption needed to be checked against the actual server implementation before treating the fix as fully correct.
- **Result:** More specific and more usable; correctness still depended on confirming the backend delete route and storage behavior.

---

## 2. Build a Login Page for Fresher Hub.

### Vague prompt
> make a login page

### Professional prompt
> **Goal:** Build a login page for the existing Fresher Hub project.
>
> **Context:** Use the attached `home.html` and the other project files as the reference. The login page should follow the existing website's design.
>
> **Constraints:**
> - Use the project's existing HTML, Tailwind CSS, and JavaScript approach.
> - Keep the design consistent with the current website.
> - Make the page clean, modern, and responsive.
> - Do not change the existing homepage structure or unrelated functionality.
> - Use the existing project files and conventions rather than introducing an unrelated design or stack.
>
> **Output:** Provide the complete required page code and explain which files need to be added or changed.
>
> **Done when:** The login page works with the existing project and visually matches the current Fresher Hub website.

### What changed in the answer
- The vague prompt did not identify the project, the design reference, the technology, or what must remain unchanged.
- The rewritten prompt supplied the project name, existing files, expected visual consistency, technology constraints, and scope boundaries.
- The assistant asked for the relevant files (`home.html`, `db.json`, and the backend/server JavaScript) before implementing authentication. The files were not available in the chat at that point, so the page could not be accurately matched to the real code.
- **Result:** The task became clearer and better scoped, but the implementation was not completed because the source files were needed to make it genuinely close to the existing code.

---

## 3. Create a SQL Report for `gym_db.sql`.

### Vague prompt
> next write sql for the report in gym_db.sql

### Professional prompt
> **Goal:** Create a report based on the actual `gym_db.sql` file.
>
> **Context:** Use the attached `gym_db.sql` as the source. Inspect its actual tables, relationships, sample data, and queries. Show me the report information before creating the file.
>
> **Constraints:**
> - Create a new Markdown file; do not overwrite the existing report.
> - Keep the report simple and easy to understand.
> - Use the actual contents of `gym_db.sql`; do not assume schema details or invent query results.
> - Wait for my approval before creating the Markdown file.
>
> **Output:** First show the proposed report contents. After I approve, create the new `.md` file.
>
> **Done when:** I have checked the report against my own notes for `gym_db.sql`, and then you check the report against the notes I provide.

### What changed in the answer
- The vague prompt only asked for SQL for a report and did not specify the source, report format, whether an existing file could be overwritten, or the approval process.
- The rewritten prompt made the attached SQL file the source of truth, required a separate Markdown file, and established an approval-first workflow.
- The earlier response supplied report queries based on previously available Gym database notes, including reports for popular classes, members with no attendance in the last month, and revenue per trainer. However, it had not inspected the actual attached `gym_db.sql` file. The later clarification correctly required checking the real SQL file before preparing the final report.
- **Result:** The rewritten prompt was more precise and safer. The earlier query suggestions were useful as a draft, but they were not verified against `gym_db.sql`; the actual report must be based on the uploaded file and checked against the user's notes.

---

## Overall comparison

| Task | Improvement from the professional prompt | Result status |
|---|---|---|
| Delete button | Specified the exact feature, expected behavior, files/data, and technical restrictions. | Proposed fix; backend `DELETE` route needs verification. |
| Login page | Specified the project, design reference, stack, and what must not change. | Waiting for source files to match the existing code. |
| SQL report | Specified the source file, separate Markdown output, simple style, and approval-first workflow. | Report content must be checked against the actual `gym_db.sql` and the user's notes. |
