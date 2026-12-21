# Moderation State Machine

Admin reference for content moderation transitions.

## States

| State | Meaning |
|---|---|
| `pending` | Awaiting initial review |
| `approved` | Passes moderation; visible to users |
| `flagged` | Suspicious; needs human review |
| `escalated` | Referred to senior moderators |
| `resolved` | Handled by a moderator |
| `hidden` | Removed from public view |
| `rejected` | Permanently denied |

## Allowed Transitions

| From | To | Trigger / Side Effect |
|---|---|---|
| `pending` | `approved` | Auto-approval or manual review — content becomes visible |
| `pending` | `flagged` | AI score above medium threshold — queued for review |
| `pending` | `rejected` | AI score above high threshold or manual reject |
| `approved` | `flagged` | Post-approval report or delayed AI flag |
| `flagged` | `escalated` | Moderator escalates to senior review |
| `flagged` | `resolved` | Moderator dismisses the flag |
| `flagged` | `hidden` | Moderator removes content |
| `flagged` | `rejected` | Moderator rejects content |
| `escalated` | `resolved` | Senior moderator clears the flag |
| `escalated` | `hidden` | Senior moderator removes content |
| `escalated` | `rejected` | Senior moderator rejects content |
| `resolved` | `flagged` | Re-flagged if new reports arrive |
| `hidden` | `resolved` | Content restored after review |
| `rejected` | `pending` | Appeal or manual requeue for re-review |

Self-transitions (`X → X`) are always rejected.

## Side Effects

- **Audit log** — every transition is recorded via `ModerationLog`
- **Notifications** — users are notified on `approved`, `rejected`, and `hidden` transitions
- **Event emitter** — `moderation.status.changed` event fired on every valid transition

## Moderator Calibration

Admins with the moderation capability can create a calibration session through
`POST /api/admin/moderation/calibration-sessions`, list its selected cases at
`GET /api/admin/moderation/calibration-sessions/:sessionId/cases`, submit
interpretations at `POST .../:sessionId/assessments`, and view aggregate
agreement at `GET .../:sessionId/results`.

Sessions accept only case IDs from the checked-in synthetic moderation corpus.
The cases response omits reference labels, and result responses contain
decision counts and agreement rates but no reviewer identities or reference
categories. Sessions live in process memory for at most two hours; they are
lost on restart and require requests to reach the same backend instance.
Unknown sessions return `404`, expired sessions return `410`, and duplicate
reviewer decisions return `409`. Do not submit live reporter content or
identifiers to this workflow.

## Report queue claims

Report queue items use a 5-minute lease. A moderator claims an available
pending report before making a decision. A claim can be renewed in 5-minute
increments, up to 15 minutes from the original claim time; expired claims must
be reacquired. Claims are serialized by locking the report row, and their
opaque token fences off stale browser sessions even if the same moderator later
reclaims the item. Resolve, dismiss, bulk-resolve, renew, and release operations
require the current claim token. Claim tokens are omitted from ordinary report
responses, and only the owning moderator can release a claim.

## Code References

- State machine logic: `src/moderation/moderation-state-machine.ts`
- State machine tests: `src/moderation/moderation-state-machine.spec.ts`
- AI moderation service: `src/moderation/ai-moderation.service.ts`
- Moderation controller: `src/moderation/moderation.controller.ts`
- Moderation log entity: `src/moderation/entities/moderation-log.entity.ts`
