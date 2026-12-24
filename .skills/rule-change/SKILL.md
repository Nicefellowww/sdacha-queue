---
name: rule-change
description: How to change a booking or cancellation rule in Sdacha Queue — from a REG-QUEUE-2 clause to code, contract and tests.
triggers:
  - the task changes a booking, cancellation or attendance rule
  - a threshold, refusal code or check order changes in backend/app/rules.py
  - a change to api/openapi.yaml that follows from a reglament clause
checks:
  - python3 tools/check_refs.py
  - npx -y @fission-ai/openspec@2.2.0 validate --all --strict
  - npx -y @redocly/cli@2.85.0 lint api/openapi.yaml
  - cd backend && uv run pytest -q
  - docker run --rm -v "$PWD:/w" -w /w tufin/oasdiff breaking base-openapi.yaml api/openapi.yaml --fail-on ERR
---

# Skill: change a booking rule

## Input

- A clause of the reglament edition in force (`docs/reglament/REG-QUEUE-2.md`, §N.M) or an owner
  decision D-NN from `docs/product/owner-decisions.md`.
- The change spec in `openspec/changes/<id>/`: proposal, spec delta, tasks.
- If neither source covers the action, or the sources conflict, stop and record the question in
  the issue. Use `requires a reglament change` for a missing rule. A triage label cannot approve it.

## Before changing booking availability for a whole window

1. Read the active §2, §3, §4 and §6, the cited owner decisions, and both `windows` and `booking` specs.
   MCP `task_context` can omit range endpoints and decisions. Check the source files directly.
   Keep pending proposals separate from approved rules. In particular, §2.5 cancels bookings.
   It gives no authority to pause or resume booking.
2. For a pause, ask the owner who may close or reopen which windows, whether staff can still book,
   what happens to existing bookings and their cancellation rights, and how repeated actions or
   cancellation interact. Resolve reason validation and visibility after reopening, and refusal
   priority for simultaneous blocks. Wait for the owner to approve and record the rules before
   writing a delta.
3. After approval, pair each `windows` transition with a `booking` outcome in the change tasks.
   Link the source, Given/When/Then, [design review](../../design/state-map.md#window-booking-review),
   contract evidence and test for each pair. Have the reviewer check those links in the PR.
4. Write failing tests first. At fixed server time with an eligible assignment, compare GET flags
   and POST for each role and overlapping block. Also have a student select a free slot before
   the teacher closes booking, then submit the stale selection. Verify rejection, no new booking
   and a refreshed view. Reopen and check both an eligible slot and one now below the lead time.
   Keep a second window as a control.

## Change

- `backend/app/rules.py` — pure rule functions, no database and no clock;
- `backend/tests/test_boundaries.py` — threshold boundaries;
- `api/openapi.yaml` — response shape, refusal code, contract version;
- `frontend/src/view.ts` — a state row per `design/state-map.md`.

## Do not change

- `backend/app/generated/models.py` and `frontend/src/api/schema.d.ts` — generated from the
  contract: `sh backend/scripts/gen.sh` and `npm run gen` in `frontend/`.
- `docs/reglament/**` — the owner changes the reglament.
- Expectations of already written tests.

## Steps

1. Take the reglament edition in force by metadata (`status: active`, `effective_from`), not by the
   highest number: `REG-QUEUE-3` is a draft.
2. Write a given → when → then scenario into the OpenSpec change and cite the reglament clause or
   the D-NN.
3. A new refusal code appeared — add it to the contract's `ErrorCode` with the clause it rests on.
   Order of edits: spec → contract → code.
4. Fix the rule in `backend/app/rules.py`. One function decides, and both the POST and the
   availability flags call it (see `booking_block`), so the flag in GET and the POST response never
   disagree at the same moment.
5. Put the threshold boundary in `backend/tests/test_boundaries.py`: three cases — a second before
   the threshold, exactly at it, a second after. Example: `LEAD_CASES = [(7201, 201), (7200, 201),
   (7199, 409)]`.
6. If the visible slot state changes, fix the state row in `frontend/src/view.ts` per
   `design/state-map.md`.

## Never

- Edit a test expectation to get a green run.
- Change the reglament to fit the code.
- Interpret a disputable rule yourself: stop and ask the owner.
- Hand-edit generated files.
- Say «done» until every command in `checks` has passed.
