# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A chat agent that helps Larkspur Airlines customers when their flights are disrupted.
Does: Looks up the booking, checks the airline's policy, and either offers rebooking or hands the customer to a human.
Number: About 15,000 tokens per customer contact, 5 ticket types, n=1 run (76,747 tokens total).
Safety check: Our evals caught the agent leaving a maybe on a voucher the policy does not allow, and they block a release if a hard-gate case fails.
Next: Tighten the tone instructions so the agent refuses plainly without hedging, then re-run all the evals to check that escalation still works where it is needed.
Still broken: The agent hedges when it should refuse — on a case where the policy allows no escalation, it offered a human review and said it could not promise the outcome, leaving a maybe open.
Lever: <cost | speed | intelligence>

## Priya asked

Costs:
Wrong:
Runs it:
Left out:
