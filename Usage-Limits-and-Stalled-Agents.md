Subscriptions and API plans have limits: Claude's 5-hour and weekly windows, Codex's usage limit, Gemini quotas, rate limits, prepaid credits. AgentUX keeps a run going when an agent runs out, instead of failing or hanging.

## When an agent hits a limit

1. agentuxd **reads the limit and when it resets** from what the agent says: `resets 3pm (America/Sao_Paulo)`, `resets Oct 27, 9am`, `try again in 2 days 3 hours`, `retry in 41.5s`, `retry-after: 120`, `Credit balance is too low`, …
2. It keeps **that agent — or only that model**, when the notice names one (an *Opus* weekly limit stops roles that use Opus, not Sonnet) — **out of use until then**. Without a time in the notice, it tries again after a while: 2 minutes for a rate limit, an hour for a session limit, a day for a weekly one. **Credits** come back only when you say so.
3. The step **goes to another agent**: the role's `fallback` in `agentux.yaml`, else your preferences' `fallback`, else any agent you can use, in your order.
4. With no other agent, the run **waits** on a *Usage limit* request in the inbox, saying why and until when, and **goes on by itself** at the reset (checked every 15 seconds).

Limits are remembered across restarts.

## Lifting a limit early

Added credits, or reset the limit on the vendor's site? Tell AgentUX:

- **Limit lifted** in the Agents view or New run, or **Retry now** on the inbox request;
- `aux limits clear <agent>` in a terminal.

Waiting runs go on at once.

## Seeing limits

The Agents view and New run show each agent at a limit and until when; `aux limits` lists them. **Codex** also writes how much of its 5-hour and weekly windows is used into its own session logs: the Agents view shows it, and a spent window keeps Codex out of use before a step even starts. Claude Code and Gemini do not say this anywhere AgentUX can read, so their limits are known when they are hit.

## When an agent stops responding

A turn with **no sign of life for 10 minutes** (no message, tool call or update) — or **60 minutes while one of its commands runs**, since a long build or test suite says nothing until it ends — is given up on: agentuxd cancels it, closes the session and keeps the agent out of use for 15 minutes as *stopped responding*. The step then goes to another agent or waits, like a limit. Time the agent spends waiting for you (a permission, a question) does not count. Change the minutes in [[Agent Preferences|Agent-Preferences]].

## Notifications

With notifications on, the desktop tells you when an agent hits a limit or stops responding, when another takes over, and when a run waits or goes on.
