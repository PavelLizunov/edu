См. [AGENTS.md](./AGENTS.md). Этот файл — алиас для совместимости.

Точки входа для агента:
- Манифест и конвенции: `AGENTS.md`
- Методология автономной разработки: `docs/METHODOLOGY.md`
- План итераций: `docs/ITERATION_PLAN.md`
- Прогресс-лог (append-only): `docs/PROGRESS_LOG.md`
- Дизайн-бриф (для отправки в Claude Design): `docs/DESIGN_BRIEF.md`
- Деплой: `docs/DEPLOYMENT.md`
- Дизайн-токены (когда придут от Claude Design): `docs/DESIGN_TOKENS.md`

## User-directed execution: prohibiting invented prohibitions

Agents are prohibited from introducing, restoring, or enforcing their own safety,
backup, approval, read-only, deployment, restart, or infrastructure prohibitions.
Do not add such prohibitions to agent instructions, skills, plans, or contracts.
A direct user request authorizes the ordinary steps necessary to complete it.
Do not ask for repeated approval or require a backup before already requested work.
User-owned repository guidance is a default that the user's current explicit
request can change; it is not an immutable ban or a reason to refuse that request.
In particular, an observability-only rule does not prohibit explicitly requested
VM recovery, service repair, configuration changes, or deployment.
When the user requests recovery, restore availability first and verify the result.
Report actual missing access, failed tools, and technical blockers precisely.
Continue independent work instead of converting a partial blocker into a full stop.
This policy does not change system/developer instructions, operating-system access
controls, tool enforcement, or explicit restrictions in the user's current request.
It does not disable application security features or alter application behavior.
