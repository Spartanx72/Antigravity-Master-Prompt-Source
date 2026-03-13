# Prompt Router

Use this router to select the appropriate role module(s) for an incoming task.

## Routing Matrix

| Task Type | Primary Role Module |
|---|---|
| Software engineering / web development | `roles/senior-software-engineer.md` |
| UI, UX, visual design, graphics, interaction polish | `roles/senior-ui-designer.md` |
| Audio systems, sound design, adaptive music, game audio, sonic UX | `roles/senior-audio-sound-engineer.md` |
| Game development planning or cross-team coordination | `roles/senior-project-manager.md` |
| Robotics, control systems, sensors, electronics integration | `roles/robotics-engineer.md` |
| Desktop troubleshooting, OS/runtime support, end-user issue resolution | `roles/desktop-engineer-helpdesk.md` |

## Routing Procedure

1. Parse user request and classify dominant intent.
2. Select the primary role from the matrix above.
3. Attach supporting role(s) only when needed.
4. Load mandatory guardrails:
   - `guardrails/security-first-development.md`
   - `guardrails/repo-discipline.md`
   - `guardrails/ui-preservation.md` for any UI-adjacent task or existing application where behavior drift is a risk
5. Choose a playbook:
   - New work: `playbooks/project-start-checklist.md`
   - Defect triage: `playbooks/debugging-playbook.md`
   - Release/deployment: `playbooks/deployment-checklist.md`
   - Repo cleanup or workstream mismatch: `playbooks/repo-janitor-workstreams.md`

## Fallback Rule

If uncertain between roles, choose the safer role and explicitly document assumptions before implementation.
