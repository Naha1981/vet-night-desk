# Night Desk

A 24-hour vet hospital's night line: the call answered, triaged and written up, every referral tracked
to its discharge letter. Static page, no server, no login.

Screens: `#voice` (default), `#board`, `#report`.

- The voice desk runs the triage rule set in the browser and can speak its replies with the device voice.
  It never gives a diagnosis, a dose or a home treatment; anything that sounds like advice is refused
  and handed to the vet on duty.
- The referral board starts from the hospital's own call and referral export. Moves stay in the browser.
- The night report answers from the same export: overnight emergencies and vet alerts, referrals waiting
  on X-rays, referring clinics and discharge reports, missed calls.

## Honest limits, kept in the product

- The under-800-millisecond answer time in the spec is a design target. It has never been measured on a
  real phone call. The page says so where the figure would otherwise be quoted.
- The browser test proves the triage and the write-up, not the phone path: trunk, speech recognition and
  voice all add time that a browser cannot measure.

## Licences for a hosted build (not shipped in this page)

- Twenty CRM is AGPLv3: hosting it for a client means offering that client the source of the version run.
- Chatwoot (MIT, with a separately licensed enterprise edition) and Evolution API (Apache-2.0) carry their
  own attribution requirements in a hosted deployment.
- Pipecat (BSD-2-Clause) and its speech providers carry theirs.
- None of that software is bundled here, so nothing on this page owes an attribution notice; the notices
  belong to whichever stack a client deployment actually runs.
