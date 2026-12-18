# GitHub Code Reviewer — Custom UI Implementation Roadmap

## Project context

Build a custom web UI for the existing n8n GitHub Code Reviewer workflow. The first scope is one public GitHub URL pointing to one Java source file per review. The UI will call the local n8n test webhook during development:

`http://localhost:5678/webhook-test/github-code-reviewer`

The workflow currently returns JSON with a `report` property containing the HTML-formatted code review. This is a learning project using Barclays as a visual reference; do not present the UI as an official Barclays product.

## How to use this roadmap

Proceed phase by phase in VS Code. Give the coding assistant only the current phase prompt. After that phase is implemented, run its verification steps and review the result before moving to the next phase. Do not implement later phases early or add unrequested features.

---

## Phase 1: Application foundation and visual direction

### Phase goal

Create the initial responsive page foundation for a professional single-file Java code review UI. Establish a Barclays-inspired visual direction using the public website as reference, while keeping the project clearly identified as a learning project. This phase is visual only: do not connect the n8n webhook or implement review submission yet.

### Copy-paste prompt for VS Code coding assistant

```text
Create the first phase of a custom web UI for my GitHub Code Reviewer learning project.

The application is for reviewing one Java source file at a time from a GitHub file URL. For this phase, build only the application shell and visual foundation. Do not implement webhook calls, form submission, review results, authentication, analytics, history, or any features not listed here.

Brand and visual direction:
- Use the organization name “Barclays” in the page branding and use a Barclays logo asset only if one is already provided in the project. Do not fabricate or redraw an official logo. If no logo asset exists, use a simple text wordmark reading “Barclays” and leave a clear place where an approved logo asset can be added later.
- Use the Barclays public website as visual inspiration for a polished, trustworthy banking-style interface, but make this clearly a learning project. Include a small “Learning project” label so it cannot be mistaken for an official Barclays application.
- Use a clean, light interface with a restrained blue-led palette, readable contrast, generous spacing, and simple surfaces. Do not invent exact brand colour codes or claim they are official. Keep colours as easy-to-adjust design tokens.
- Use professional typography with accessible font sizing. Prefer system fonts unless the project already includes a chosen font.
- Create a professional page header with the Barclays wordmark/logo area and the application title “GitHub Code Reviewer”. Add a simple footer identifying this as a learning project.
- Add the main content area with a clear heading and a brief explanation that the tool reviews one Java file from a GitHub file URL. Include a visually clear, empty placeholder panel for the future input and review result, but do not add a functioning form in this phase.
- Use suitable simple icons only if an icon set is already present; otherwise use text or basic inline symbols and avoid adding dependencies.
- Follow the existing project structure and framework if files already exist. If the project is empty, first inspect the folder and use the simplest setup appropriate to the existing environment rather than assuming a framework.
- Keep the implementation focused, maintainable, and accessible: semantic page landmarks, keyboard-visible focus styles, useful heading order, and sufficient text contrast.

Before changing files, briefly inspect the current project and tell me what framework or files are already present. Then implement only Phase 1 and summarize which files you changed.
```

### User-facing verification steps

- [ ] Open the app in a browser and confirm the page loads without errors.
- [ ] Confirm the header shows “Barclays” (or the provided logo asset), “GitHub Code Reviewer,” and a visible “Learning project” label.
- [ ] Confirm the page explains that it reviews one Java file from a GitHub file URL.
- [ ] Confirm there is a placeholder for the future input/results area, with no active submission behavior yet.
- [ ] Use the keyboard to navigate the page and confirm focus is visible.

### Phase 1 completion checkpoint

Review the page and confirm the overall branding, layout, and responsive behavior before starting Phase 2. If you want a different visual direction, revise Phase 1 before continuing.

---

## Phase 2: GitHub Java file URL input and validation

### Phase goal

Replace the Phase 1 placeholder with an accessible input for one GitHub Java source file URL. Add client-side validation and clear feedback, but do not call the n8n webhook yet.

### Copy-paste prompt for VS Code coding assistant

```text
Implement Phase 2 of my GitHub Code Reviewer learning project, building on the existing Phase 1 page. First inspect the current files and preserve the established Barclays-inspired visual design, responsive layout, “Learning project” label, and text wordmark. Do not invent or approximate an official logo.

In the review workspace, replace the placeholder with a form that contains:
- A clearly labelled text input for one public GitHub file URL.
- Helper text saying to provide a link to one Java source file, not a repository or folder URL.
- A primary button labelled “Review Java file”.
- A small note that the tool reviews one file per request.

Add client-side validation only:
- If the input is empty, show an inline, accessible validation message.
- Require a valid-looking GitHub file URL that points to a `.java` file. Validate the URL structure without claiming that the file exists or is publicly accessible; that can only be confirmed when the backend fetches it in a later phase.
- If invalid, explain that the user should paste a GitHub file URL ending in `.java`.
- Keep the form usable by keyboard and screen readers. Associate the label and validation feedback with the input, expose invalid state accessibly, and preserve visible keyboard focus.
- Do not submit to n8n, make network requests, display fake loading/success states, or create review results in this phase. The button can validate the value and show the validation message; for a valid URL, it should indicate that review submission will be connected in a later phase without pretending a review ran.

Keep the existing project structure and framework. Make only the changes needed for this phase. After implementation, summarize the files changed and how to perform the checks below.
```

### User-facing verification steps

- [ ] Confirm the review workspace shows a labelled GitHub Java file URL input and “Review Java file” button.
- [ ] Submit with the field empty; confirm an inline validation message appears and is accessible to assistive technology.
- [ ] Enter a non-GitHub link or a GitHub repository URL; confirm the input is rejected with a clear message.
- [ ] Enter a GitHub file URL ending in `.java`; confirm it passes URL-format validation and that no network request or review is started yet.
- [ ] Use keyboard navigation to reach and operate the field and button; confirm focus is visible.
- [ ] Resize to mobile width and confirm the form remains readable and usable.

### Phase 2 completion checkpoint

Review the URL field, validation behavior, accessibility, and mobile layout. Do not proceed to webhook integration until these checks pass.


---

## Phase 3: Connect the form to the local n8n webhook

### Phase goal

Submit one GitHub Java file URL to the existing local n8n test webhook, show a simple loading state, display the returned report, and show a clear error if the request fails.

### Copy-paste prompt for VS Code coding assistant

```text
Implement Phase 3 of my GitHub Code Reviewer learning project in the existing app. First inspect the current code and preserve the Phase 1 visual design and Phase 2 URL field and basic validation.

Connect the form to this local n8n test webhook using a POST request:
http://localhost:5678/webhook-test/github-code-reviewer

Send a JSON request body with the exact property name expected by my n8n workflow:
{ "GitHub URL": the URL entered in the form }

The workflow response has been confirmed in Postman as JSON containing a `report` property. Its value is HTML generated by the n8n Markdown node. When a valid URL is submitted:
- Prevent the browser's default form submission.
- Show a simple loading message and disable the submit button while waiting.
- Send the POST request with a JSON content-type header and the body above.
- If the request succeeds and the response contains a non-empty `report` value, display that returned report in the review workspace as formatted HTML. Handle the response as untrusted content: do not execute scripts, event handlers, or other active content from it; sanitize it using an existing project dependency if one is already available. Do not add a dependency without first telling me why it is needed.
- If the request fails, returns a non-success status, or has no usable `report`, show a simple error message that tells the user the review could not be completed. Keep the entered URL so they can retry.
- Re-enable the button after success or failure so another file can be reviewed.

Important local-development note: this URL uses `localhost`, so it only works when n8n is running on the same computer as the browser. Do not replace it with a production URL or add deployment configuration. Keep this phase limited to the working local connection and straightforward loading, success, and error feedback. Do not add history, accounts, analytics, elaborate animations, or extra validation.

After implementation, summarize the changed files and provide simple steps to try one review.
```

### User-facing verification steps

- [ ] Ensure the n8n workflow is listening for a test event, then submit a public GitHub URL for one Java file from the UI.
- [ ] Confirm the UI shows a loading message while waiting.
- [ ] Confirm the returned report appears in the workspace and is readable.
- [ ] Submit an invalid or unavailable URL and confirm a clear error appears and the URL remains available for retry.
- [ ] Confirm the submit button becomes usable again after success or failure.

### Phase 3 completion checkpoint

Confirm that the UI can call the local n8n test webhook and display its report before starting any end-to-end testing or deployment work.


---

## Phase 4: End-to-end verification and corrections

### Phase goal

Correct report numbering and verify the finished UI and workflow with real evidence. Keep this phase focused on the existing single-file review flow.

### Copy-paste prompt for VS Code coding assistant

```text
Review the completed GitHub Code Reviewer app and its n8n workflow. Fix report heading and list numbering so sections are sequential and headings are not duplicated or malformed. Verify the valid-input flow from browser UI through the local webhook to the HTML report, and verify that invalid repository/folder URLs show the inline .java validation message without submitting. Check loading, disabled controls, failure messaging, retained URL, and button recovery. Inspect sanitization so scripts, event handlers, unsafe links, and active content are not executed. Capture evidence of the full report and a successful n8n execution with green paths. Record the browser, endpoint, and any CORS or connectivity limitation; do not describe mocked checks as live end-to-end success. Summarize remaining gaps rather than assuming them resolved. Do not add deployment, accounts, history, analytics, or unrelated features.
```

### User-facing verification steps

- [ ] Submit a valid public Java file URL while the n8n test listener is active.
- [ ] Confirm the UI loading state, report display, and control recovery.
- [ ] Submit a folder/repository URL and confirm client-side rejection with no webhook request.
- [ ] Confirm a request failure leaves the URL available for retry.
- [ ] Capture the full report and the corresponding successful n8n execution.
- [ ] Record any browser CORS or local connectivity limitation accurately.

### Phase 4 completion checkpoint

Keep separate evidence for UI validation, report rendering, and n8n execution. Repeat live checks required by the assessor and record any remaining limitations.
