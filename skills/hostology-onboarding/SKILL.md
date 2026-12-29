---
name: hostology-onboarding
description: Use when a venue user asks to set up their venue in Hostology, asks what is left to do in their venue setup or onboarding checklist, or wants to carry on setting up their venue.
---

# Hostology Onboarding

Walk the user through their venue's setup checklist, one step at a time, until every step that applies is done.
The Hostology venue connector's own guidance governs how each tool is used; this skill only sets the course of the
conversation.

## 1. Open

Call `list_venues` to find the venue and where its setup has got to.

## 2. Say where things stand

Tell the user which steps are done and which are still to do, using the plain names in the table below, never the
keys. Say which step comes next.

- **Still to do** is what `stepsNotDone` lists.
- **Done** is what the venue's full checklist shows as `done` and not `notApplicable`. A step missing from
  `stepsNotDone` is not necessarily done: it may not apply to this venue, or may not be on its checklist. Do not bring
  up a step that doesn't apply or isn't on the checklist.
- **How far along** is `percentComplete`. Give it only when the result carries it and `stepsTotal` is above 0.
  Otherwise give no percentage, and do not work one out.

## 3. Do the tool work first

Take the steps among `billables`, `accommodation`, `packages`, `enquiry-workflow` and `event-workflow` that are in
`stepsNotDone` with the user, in that order, one at a time. When a step's work is finished, tick it with
`complete_onboarding_steps` and move on.

## 4. Then the portal steps

Go through the rest of `stepsNotDone` in the table's order. For each one, say what it is and where it is done, and
wait for the user to tell you it is done. Then tick it with `complete_onboarding_steps`. If the step comes back as an
error, tell the user and carry on to the next step. If the user can't finish a step now, leave it unticked and carry
on.

## 5. Close

Call `list_venues` again. If it shows sample data still present, offer to remove it with `remove_sample_data`.
Then, if `stepsNotDone` is empty, confirm that the venue's setup is complete. If it is not, say which steps are left
and how far along the venue is, on the same terms as in section 2.

## The steps

These are all the steps a venue can have; a venue's own checklist may have fewer.

| key | plain name | where it is done |
|---|---|---|
| `onboarding-questionnaire` | Complete your onboarding questionnaire | the venue Dashboard |
| `venue-details` | Add your venue details | Venue Settings -> Venue Details |
| `media-images` | Upload media images | the Media page, opened from this step on the venue Dashboard's setup checklist |
| `billables` | Set up your billables | with the assistant (Billable Items and Pricing in the portal) |
| `packages` | Set up your packages | with the assistant (Billable Items -> Packages in the portal) |
| `accommodation` | Add your accommodation | with the assistant (Billable Items -> Accommodation in the portal) |
| `take-payments` | Set up taking payments | Venue Settings -> Integrations, by connecting Stripe |
| `documents` | Import your documents | Planning -> Documents |
| `templates` | Build your templates | Templates -> Itineraries |
| `invite-colleagues` | Invite your colleagues | My Team, in the account menu |
| `import-enquiries` | Import your existing enquiries | ask your Hostology contact to import them |
| `email-templates` | Build your email templates | Templates -> Email Templates |
| `enquiry-workflow` | Set up an enquiry workflow | with the assistant (Planning -> Workflows in the portal) |
| `connect-inbox` | Connect your inbox | Venue Settings -> Integrations |
| `email-hub` | Configure your Email Hub settings | Venue Settings -> Application Settings |
| `test-enquiry` | Send a test enquiry | send an email to the connected inbox and check it arrives in the Email Hub |
| `import-events` | Import your existing events | ask your Hostology contact to import them |
| `itinerary-template` | Create an itinerary template | Templates -> Itineraries |
| `event-workflow` | Set up an event workflow | with the assistant (Planning -> Workflows in the portal) |
| `event-templates` | Assemble event templates | Templates -> Event Templates |
| `suggested-suppliers` | Upload your suggested suppliers | Planning -> Suppliers |
| `test-event` | Add a test event | Events: create one and check it |
