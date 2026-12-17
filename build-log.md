# Build log
## <date> · <version> · <stage or decision point>
Decision:      what I decided, in one line
Why:           the reason, with a number if I have one
I rejected:    the other option, and why not
Provisional:   assumptions I am treating as true, who checks them, and when
Still unsure:  anything I want to come back to

## 2026-12-17 · V1 · Outcome sentence

**Decision:** When I finish V1, I will test it on my reference scenario: inside refund-service, I type "The test test_refund_rounding is failing. Fix it." In the ideal case, it should fix it in at most 6 steps, 60 seconds and ₹10:
1. Understand the query and check if I gave enough information
2. Reproduce the failing test
3. Observe the environment
4. Propose a fix
5. Apply the fix, only after I approve
6. Run all 211 tests again, and say done only if they pass

Extra : These steps and numbers are only for this reference scenario. The agent will be generalized to any project, and nothing about refund or pytest is built specifically into it.
so when we will finish the V1 we will test that agent in our referance scenario and compare the numbers but our model will not be built into that referance scenario specifically to make it pass, that will be of no use even if it passed at that time.

**Why these numbers?:** I compared it with the cheapest best case for a human: a company hires a remote engineer in India, who fixes it in 5 minutes for about ₹17 (about $0.19). At 60 seconds and ₹10, my agent is 5 times faster and about 40% cheaper than even that.

**I rejected:** Comparing with a US engineer (about $3 for the same 5 minutes), because I want to beat the cheapest case. Counting my approval or the loop-back steps, because a human does the approval and loops are not part of the ideal case.

**Provisional:** The 6 steps, 60 seconds and ₹10 are targets, not measured yet. The human cost is a rough estimate. I check my three numbers when I test V1.

**Still unsure:** The maximum number of steps when it loops back. I decide it in Stage 4.

## Conversation log
| Stage | Questions | Assistant (C = Claude, G = ChatGPT) | Decision reached | Open unknowns and owner | Artifact section |
|---|---|---|---|---|---|

## Where Claude and ChatGPT disagreed
| Stage | Question | Claude said | ChatGPT said | What I decided, and why |
|---|---|---|---|---|
