# Regression testing

## Required browser walkthrough (Edge or Chrome)
- [ ] Select External Meeting; use Back / Next between all five stages.
- [ ] Edit Candidate 1; original captured statement remains unchanged.
- [ ] Drag Candidate 2 between Meeting Outcome and Delivery Context; choose Scope / Technical.
- [ ] Move a card using click/keyboard category buttons and change detailed classification.
- [ ] Verify classification does not change Unconfirmed status.
- [ ] Stage 4: Candidate 1 → NO → Clarification Required; NO branch selected.
- [ ] Enter a clarification note with punctuation and line breaks; YES remains disabled.
- [ ] Expand Clarification History; note is unchanged and separate from source evidence.
- [ ] Return to CPM Review; status becomes Unconfirmed, YES enabled, initial note preserved.
- [ ] While Unconfirmed, append newly confirmed clarification in the editable note field; verify the original text is not erased.
- [ ] Expand and collapse Clarification History; verify the full original-plus-appended text is shown.
- [ ] Expand Clarification History in Unconfirmed state; original note is unchanged.
- [ ] Click YES; status becomes Validated only by explicit action. Expand Clarification History again; both initial and appended text remain unchanged.
- [ ] Stage 5: select Customer Minutes and Project Tracker; both outputs update.
- [ ] Verify no item enters Project Tracker unless both Validated and explicitly routed.
- [ ] Reset Demo; four original candidates, statuses, notes and destinations restored.
- [ ] Confirm Design Questions remain accessible and collapsed by default.

## Automated checks
- JavaScript syntax check.
- Node.js offline regression assertions: status guard, original and appended note preservation, history visibility, return-to-review, explicit validation, destination gating, reset.

## Remaining verification
Actual browser drag events, keyboard focus, and responsive appearance still require manual browser testing. **Deployment has not been completed.**
