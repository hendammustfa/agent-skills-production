---
name: publish-ops-scheduler
description: Turn a folder of finished media into a multi-channel publishing plan with fixed daily slots, a pre-publish quality gate, a status log and an escalation report when a slot fails. Use when content must go out on a schedule across several channels and nothing may silently miss its slot.
license: Commercial use by the buyer. Resale or redistribution of this file is not permitted.
---

# Publish ops scheduler

A folder of finished files is not a publishing operation. This Skill turns it into one: named slots, a gate that runs before every publish, a log that proves what went out, and a report that names what did not.

## 1. Inputs

| Input | Notes |
| --- | --- |
| Channels and slots | Channel, platform, and the exact local time for each slot |
| Media folder | Finished files only. A file still being edited is not scheduled |
| Naming rule | `channel_serial_topic_length` so a file can be matched to its slot |
| Visibility target | Public, unlisted or private, and when it must be public |
| Escalation contact | Who hears about a failure, and how fast |

## 2. Build the plan

For each channel, list every slot for the next seven days:

| Date | Slot time | Channel | File | Title | Status |
| --- | --- | --- | --- | --- | --- |

Rules:

- One file per slot. A file used twice needs a second slot written down, not a memory.
- Keep two days of finished media ahead of today. Less than that is a warning in the report, not a silent risk.
- Slots that depend on a platform's review time (a short can sit in review) get a buffer: publish earlier, verify later.

## 3. Pre-publish gate

Before each publish, confirm all of these and write the answers down:

- [ ] File matches the slot's naming rule and its duration is within the platform limit
- [ ] Resolution and audio spec are right for the platform
- [ ] Title, description and tags are filled and accurate
- [ ] Thumbnail or cover set, and it reads at small size
- [ ] Visibility set to the target, not left on the platform default
- [ ] The account is the right one for this channel

Any unchecked box stops the publish. A missed slot is reported; a wrong publish is not undoable.

## 4. Publish and verify

1. Publish.
2. Open the published item in a fresh view and confirm: it exists, the visibility is the target, the title and thumbnail are the intended ones, and it plays.
3. Only then mark the slot done in the log.

If the platform holds the item for review, mark it `pending_review` with the time, and verify again when the review window closes.

## 5. Log line

One line per slot, appended, never edited later:

```
2027-01-02 14:35 | tumanina | short 06 | public | verified 14:38 | ok
2027-01-02 19:35 | tumanina | short 07 | pending_review 19:36 | verified 20:10 | ok
```

Statuses: `ok`, `pending_review`, `failed`, `skipped`. A slot with no line did not happen.

## 6. Daily report

- Slots planned, published and verified, with the count.
- Anything that failed or is still pending, named by slot.
- Media remaining ahead of today, in days.
- Anything that changed outside the plan, said plainly.

## 7. Escalation

- Slot failed, or still not public 30 minutes after its time: report it immediately, with the error text and the account state. Do not retry more than twice.
- A checkpoint, a login challenge or an account warning on the publishing account: stop publishing on that channel and report. Do not attempt to clear it; the account owner does that.
- Rights claim or muted audio on a published item: report it the same day and keep publishing unless told otherwise.

## 8. Failure rules

- Never mark a slot done from the upload screen alone; verify the published item.
- Never fill a missed slot by publishing two items at once later; report the gap.
- Never change a title, thumbnail or visibility of an already published item without saying so.
