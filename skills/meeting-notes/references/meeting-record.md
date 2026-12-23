# Meeting record

Use these layouts when the project has no established format. The examples describe one fictional call in `docs/meetings/2026-12-22-booking-cancellations/`. Replace the details with evidence from the meeting. Omit empty sections and unavailable links. Keep the meeting date and agreed deadlines. Omit transcript timestamps throughout.

## summary.md

Write for someone who missed the meeting. Start with the outcome and its impact. If nothing was decided, lead with the question blocking progress. Include only confirmed participants.

Group related decisions by topic. Give enough context to explain why each choice was made, including any exceptions. Distinguish rejected options from decisions postponed for later. Link to the checklist for assignments.
This should be a summarization of the whole meeting. Don't leave out any parts, even when they can't be grouped neatly into a category.

```markdown
# Booking cancellations

22 December 2026 · Jo Rivera, Ren Chen

[Action items](action-items.md) · [Edited transcript](transcript.md)

A customer who taps Cancel twice should get the same confirmation both times.
Only one seat should become available. The cancellation cutoff stays unchanged.

## Decisions

### Repeated cancellations

A slow response can make a customer think the first tap failed. If the customer
retries before class starts, show the original confirmation. Release the seat
only once, even if both requests arrive together.

[BOOK-4](../../requirements/booking.md#book-4) · [Issue #17](https://github.com/example/bookings/issues/17)

### Cancellation cutoff

Keep the cutoff at the start of class. The team rejected a ten-minute grace
period because instructors need a final attendance list when class begins.

## Open questions

- Should the Cancel button show progress while the request is pending?
- Does the same double-tap problem affect rescheduling?
- Do customers receive duplicate receipts when they retry? Support will check
  two recent cases before the team decides whether to change email delivery.
```

## action-items.md

Write for each person doing the work. Use one checkbox per deliverable and start with a verb. Include a deadline only if agreed. Link the relevant issue or decision beside the task.

Group tasks by person. Include commitments and concrete next steps implied by the discussion in one checklist, without labels. Use **Unassigned** when the conversation leaves ownership unclear.

When someone takes ownership of an existing task, move its checkbox to their list. Preserve completed boxes and human edits on a rerun.

```markdown
# Action items · Booking cancellations

22 December 2026 · [Meeting summary](summary.md)

## Ren Chen

- [ ] Check two support cases for duplicate receipts and report the findings
  by 25 December 2026. [Open question](summary.md#open-questions)

## Jo Rivera

- [ ] Add the simultaneous retry case to the acceptance criteria for
  [issue #17](https://github.com/example/bookings/issues/17).
- [ ] Show progress on the Cancel button while the request is
  pending so customers know the first tap registered.
  [Discussion](transcript.md#repeated-taps)

## Unassigned

- [ ] Verify that the attendance list shows one released seat after a retry.
  [Decision](summary.md#repeated-cancellations)
- [ ] Check whether the same double-tap problem affects
  rescheduling. [Discussion](transcript.md#repeated-taps)
```

## transcript.md

Write for someone checking how a decision was reached. Keep topics in conversation order and start each turn with a speaker label. Combine adjacent fragments from the same person. Use **Unidentified speaker** when attribution is uncertain.

Remove filler and private details. Preserve corrections, disagreements, conditions and exact quantities. Keep the difference between “might” and “will”. Label the record as condensed so readers know the wording was edited.

```markdown
# Booking cancellations · Edited transcript

22 December 2026 · [Meeting summary](summary.md)

Condensed for clarity. Speaker turns have been edited and private details removed.

## Cancellation window

**Jo Rivera** — Could we let customers cancel up to ten minutes after class starts?

**Ren Chen** — Instructors need the final attendance list when class begins.

**Jo Rivera** — Let's keep the current cutoff, then.

## Repeated taps

**Ren Chen** — On a slow connection people tap Cancel again. That can release
a second seat.

**Jo Rivera** — Before class starts, show the original confirmation on retry.
Even if the requests arrive together, release one seat. I'll add that case
to issue #17.

**Ren Chen** — Agreed. We should also check the attendance list after a retry.

**Jo Rivera** — Yes, let's do that. I own the booking form. We should probably
show progress on the Cancel button while the request is pending.

**Ren Chen** — The rescheduling screen feels slow too. I wonder if people
are tapping twice there as well.

## Receipts

**Ren Chen** — We don't know if customers are getting two receipts. I'll check
two support cases and share the results by 25 December.

**Jo Rivera** — Let's wait for those results before changing the emails.
```
