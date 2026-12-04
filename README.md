# CPM Meeting Outcome Validation Flow

Offline fictional demonstration application. **Not deployed.**

## Run locally
Extract the ZIP and open `index.html` in a modern browser. All assets are relative and local. No server, network, API, login, or external dependency is required.

## Workflow
Meeting Source → Capture → Drag/Classify → CPM Review & Confirm → Route Validated Information.

## Controls
- Classification never confirms an item.
- Clarification Required disables YES. Record the note and select Return to CPM Review; append further clarification while Unconfirmed before explicitly confirming.
- Clarification History is viewable in every status; the note is not confirmation evidence by itself.
- Original captured evidence is separate from clarification notes.
- Validated does not mean Official Project Record. Project Tracker requires explicit destination selection.
- Multiple destinations are supported; no publishing or real-system updates occur.
- Fictional candidate 3 is prevalidated in the unchanged demonstration data.
- Design Questions remain intentionally unresolved.

## Files
- `index.html`: application interface
- `css/styles.css`: presentation
- `js/app.js`: local workflow logic
- `TESTING.md`: regression checklist and test status
