# Daily Appointment Reminder List (Dental Clinic Demo)

A demo automation built with n8n that reads a clinic's appointment Sheet
every afternoon and sends the receptionist a ready-to-use reminder list
for tomorrow's patients.

## Demo video
https://drive.google.com/file/d/1U9lSaFA0RxNIDcNoyR0L5O6MfN5V2lqx/view?usp=drive_link

## Screenshot
![Workflow canvas](https://drive.google.com/drive/folders/1QAuCqrQ-GKx2VsbPQMjChKLjRL70vyg9?usp=drive_link)

## What it does
Every day at 4pm, the workflow reads the appointment Google Sheet, picks
out tomorrow's patients, leaves out cancelled ones, and sends the
receptionist one Telegram message with each patient's details and a
ready-to-send reminder. Rows with problems are reported separately, and
an empty day still gets a message, so silence never means "broken."

## The problem it solves
Clinics lose money when patients miss appointments without warning. A
receptionist typing reminders by hand is slow, and errors creep in:
reminders to cancelled patients, or patients missed because a date was
typed in an unusual way.

## How it works
Trigger: Schedule Trigger, every day at 4pm (Lagos time).

Steps:
1. Read every row from the appointment Sheet.
2. Prepare each row with helper values: tomorrow's date, a cleaned-up
   status, whether the date is readable, and whether name, phone and
   time are filled in.
3. Sort each row into one of four routes:
   - Skip: cancelled appointments, and blank items from an empty Sheet
   - Warn: rescheduled patients, unreadable dates, missing name/phone/time
   - Include: appointments due tomorrow
   - Fallback: appointments on other days (ignored)
4. Gather the Include rows into one message and send it.
5. Gather the Warn rows into one message and send it.
6. A separate branch counts tomorrow's patients. If there are none, it
   sends "No appointments tomorrow."

Design choice: the workflow only reads the Sheet. It never writes to it,
so a bug cannot damage patient records.

## Tools used
- n8n Cloud (Schedule Trigger, Google Sheets, Edit Fields, Switch,
  Aggregate, IF, Telegram)
- Google Sheets
- Telegram Bot API

## Testing
Tested with fake data only, one change at a time. Cases covered:
cancelled status in different spellings and with extra spaces,
unreadable dates, a rescheduled patient, missing name, phone or time,
appointments on other days, a day with no appointments, an empty
Sheet, a deliberately wrong Telegram Chat ID, and a scheduled run
firing by itself at a set time.

## Bugs found and fixed
1. **A helper value was stored as text.** "dateOk" was saved as the
   word "true", so the check "=== true" never matched. Fixed by changing
   the field type to Boolean.
2. **Incomplete rows slipped into the list.** A missing name produced
   "Hi , reminder." Fixed by adding a name/phone/time check and a new
   warning reason.
3. **A one-letter spelling mismatch.** I created "dataOK" but the rules
   read "dataOk." Names are case-sensitive, so the rules never saw it.
   Fixed by matching the spelling exactly.
4. **An empty Sheet sent no message at all.** With zero rows, nothing
   passed forward, so no node ran. Fixed by turning on Always Output
   Data and making the Switch skip the blank item.
5. **A wrong Chat ID fails silently.** Continue On Fail keeps the
   workflow running but hides the failure. Not fixed in this version
   (see below).

## Known limits and what I would add next
- Messages go to the receptionist, not to patients. Automatic WhatsApp
  or SMS sending needs Meta approval or a paid provider.
- The list is designed for roughly 25 appointments a day. Longer lists
  would need splitting, because Telegram limits message length. I have
  not load-tested this.
- An Error Trigger workflow that alerts the owner when something fails.
- A booking form with a date picker, to prevent unreadable dates.

## Author
Samuel
GitHub: github.com/adepegba102-cpu
