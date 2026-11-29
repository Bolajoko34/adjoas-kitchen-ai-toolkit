# Intake Automation (Make)

A scenario that runs every 15 minutes. No keys or connection details are stored in this repository.

## Modules, in order

1. Google Forms, Watch Responses. Form fields are listed in form-fields.csv. Set Choose where to start to From now on for live use.
2. Google Gemini AI, Generate a response. Model: gemini-3.5-flash-lite. System prompt in gemini-system-prompt.md. The user message maps all ten form answers, one per line. All six extra switches (function declarations, URL context, Google Search grounding, code execution, Google Maps grounding, file search) are set to No. Generation configurations and Thought Signature stay empty.
3. JSON, Parse JSON. Input: the Text value inside Candidates, Content, Parts of module 2. Data structure: twelve text fields matching the prompt.
4. Google Sheets, Add a Row. Table contains headers: Yes. Use column headers as IDs: Yes. Columns: Customer Name, Contact, Email, Event Date, Event Type, Guest Count, Menu Items, Dietary Restrictions, Delivery or Pickup, Additional Notes, Status, Flags. Map each column from module 3.
5. Gmail, Send an email. A filter on the connection into this module lets a run through only when Email exists. Template in confirmation-email.html. Body type: Raw HTML.

## Behavior

- A complete submission gets Status complete.
- A missing or unreadable required field gets Status needs_review and a note in Flags.
- A submission with no email is still saved. Only the thank-you email is skipped.

## Things that broke, and the fix

- Module order. Parse JSON must sit between Gemini and Sheets. Insert it by adding a module at the end of the chain and rebuilding, not by dragging.
- Field mismatch. The prompt, the Parse JSON structure, and the sheet columns must list the same fields.
- Gmail error insufficient authentication scopes. Reconnect Gmail and grant both permissions Google offers.
- Gemini model retired. Pick the current Flash-Lite model in module 2.
- Make shows a reauthorize reminder for the Gmail connection about once a year.
