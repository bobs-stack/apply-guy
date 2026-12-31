# Browser notes

Lessons from real application runs. Sites change, so trust what is on the page over these notes.

## Everywhere

- Decline optional cookies first. The banner often blocks clicks.
- Attach a PDF with the browser's file upload tool. Find the file input and upload to it without clicking it, since clicking opens a system window you cannot see. After one or two failed tries, give the user the PDF, ask them to attach it, and keep going with the rest of the form.
- Yes and No can switch places between questions. Choose by the words, never by position, and read the answer back.
- Labels like Job Title and From repeat across blocks. Never fill by label alone.
- Sites can drop entries after a save, a resume upload, or stepping back. Check the Review page last.
- Do not close tabs in the tab group. If the group disappears, tell the user right away and reopen the application in a new one.

## Workday

- If a link ending in `/apply` shows page not found, remove `/apply` and everything after it before calling the job closed.
- Date boxes often ignore typed values. Open the calendar icon and click the month, then check for "From is required" errors.
- Type role descriptions with real keystrokes. Text set by script may not save and shows as "No Response" on Review.
- School and field of study are type-ahead boxes. Type, press Enter, then click the result. If nothing fits, leave it blank and tell the user.
- For skills, type one, press Enter, wait a few seconds, click the exact match, then do the next.
- Long dropdowns may not filter by typing. List the options and click the right one.
- The text message opt-in can appear twice. Make both answers match.

## Greenhouse

- A form inside a company page may sit in an embedded frame (often `grnhse_iframe`) that you cannot read. Open the frame's address directly in the same tab.
- Location and school boxes redraw as you type. Type slowly, click the suggestion, then reread the page.

## Lever

- Checkboxes can trigger a human check. Fill in text fields first. If a check appears, leave it for the user and list the boxes still to tick.

## Ashby

- A second application to the same company from the same email can be merged or blocked. Tell the user before filling one in.

## CATS

- Attaching the resume can overwrite fields you already filled, including putting the name in capitals. Reread and correct every field after the upload.

## SuccessFactors

- An old profile can remain after a new resume is uploaded. Open the stored profile and compare its jobs and dates with the resume.
