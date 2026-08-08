# LLM Usage — One-Pager

## Which LLM, and why
**GPT-5**, via TCS GenAI Lab gateway (`genailab.tcs.in`), wired through `app/llm_client.py` (LangChain `ChatOpenAI`).

**Why:** the platform's LLM calls are wording-only — turning ML output + rule-based facts into plain English — not reasoning or decision-making. Any capable chat model would work; GPT-5 was used because it's what the TCS gateway provides. Model is swappable via `.env` (`TCS_CHAT_MODEL`) with no code change.

**Benefits of this design:**
- Rules/ML decide *what* happened; GPT-5 only phrases it — keeps outputs grounded, not hallucinated
- Deterministic fallback template if GPT-5 is unreachable — pipeline never breaks
- Model-agnostic client — not locked to one vendor

## Where prompts live, and what they say

**`app/agents/explanation_agent.py` — root-cause narrative**
> "You are a predictive-maintenance root-cause advisor... Only reason from the data provided. Never invent sensor values, dates, technician names, or maintenance actions not present in the context... Respond as JSON with exactly these keys: root_cause_hypothesis, confidence, confidence_reason, recommended_action, limitations. Keep the whole response under 130 words."

**`app/agents/workorder_agent.py` — work-order wording**
> "You write concise industrial maintenance work-order descriptions... Reword the template into a clear, professional work-order description. Do not add steps not implied by the template. Respond as plain text, under 60 words, no markdown."

Both are grounded: the LLM only receives JSON context assembled by rule-based/ML agents upstream, never raw database access.

## Token consumption (estimated — no live calls made yet)

No `max_tokens` cap is set anywhere in the code — calls run on the gateway's default limit.

| Call | Est. tokens/call |
|---|---|
| Root-cause explanation | ~550–800 |
| Fleet chat Q&A | ~500–2000+ (scales with fleet size, full snapshot sent uncapped) |
| Work-order wording | ~250–400 |

**Risk:** the "under N words" instructions aren't enforced by `max_tokens`, and alerts auto-fire every ~30s per persistently-critical asset with no rate limit or budget guard.
