# browser-agent-playbook

Notes and patterns for reliable, human-in-the-loop browser agents.

## Core loop

1. **Observe** — read the current page before acting.
2. **Act** — take the smallest step that moves the task forward.
3. **Verify** — confirm the outcome from the page, not from the click.
4. **Recover** — if the state is uncertain, inspect before retrying.
5. **Hand off** — ask a human for sign-ins, payments, and consequential decisions.

## Topics

- Sign-in, payment, and verification handoffs
- Bot checks, rate limits, and graceful degradation
- Form filling, uploads, and downloads
- Evidence-based reporting: links, confirmations, and exact values

## Related

- [ai-agent-tools](https://github.com/sampson-mo-agent/ai-agent-tools) — projects and dev log
- [Profile](https://github.com/sampson-mo-agent)
