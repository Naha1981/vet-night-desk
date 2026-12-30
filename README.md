# Night Desk — vet emergency calls and referrals

A single-page analyser for a 24-hour veterinary referral hospital. It answers four questions from the hospital's own call and referral export, in the browser, with no server and no login:

1. Which emergencies came in overnight, and how long before a vet was alerted?
2. Which referrals are still waiting for X-rays, and how old are they?
3. Which referring clinics send the most work, and who never gets a discharge report?
4. How many calls rang out or were abandoned, and at what hours?

It also runs the voice agent's triage rules on what a caller says: urgency, red flag, whether the ICU desk is alerted, and where the agent refuses medical advice and hands the call to a vet.

## Input

`calls.csv` — call_id, received_at, channel, caller_type, urgency, species, red_flag, pet_name, owner_phone, referring_clinic, pipeline_stage, answered, abandoned, wait_seconds, vet_alerted_at, estimated_case_value_zar

Load your own file with "Load your own export". It is read with the browser's FileReader and never uploaded anywhere.

## Calculation rules

- After hours is a call received between 19:00 and 07:00, read from the call time in the export.
- Vet alert time = alert timestamp minus call time. No alert timestamp counts as no alert recorded, never as a fast alert.
- A referral waiting for X-rays is any call whose pipeline stage says X-rays are outstanding. Age runs to the last call in the export, not to today.
- Unanswered is what the export marks as not answered; abandoned is shown separately.
- Case value is the CRM's estimate on the call, not an invoice.

## What this does not do

The voice agent itself needs a server, a phone line and a speech model: Pipecat, SIP or Twilio, and Twenty CRM for the pipeline. None of that runs on free static hosting, so this page is the reporting half and starts from the call export. The triage panel runs the agent's real rule set in the browser so the logic is inspectable, but the voice that answers the phone is a server process.

## Deployment

Static HTML, one file. `index.html` is the whole app. Served from GitHub Pages; no build step, no dependencies.

Built by NahaLabs from the Pipecat + Twenty CRM veterinary build spec. The sample data is fictional.
