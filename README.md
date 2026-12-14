# Call debrief agent

An agent for Customer Success Managers. Give it a client call transcript, and it returns:

- a short summary
- action items with an owner and a due date
- churn signals and expansion signals, each backed by a quote from the call
- a CRM update with account health
- a follow-up message for the client, ready to review and send

The agent drafts; the CSM reviews and sends. It never invents commitments and marks every inferred date.

## Files
- `SKILL.md`: the agent's instructions (a Claude skill)
- `examples/sample-transcript.md`: a fictional client call
- `examples/sample-output.md`: what the agent returns for that call

## How to run it
Add the folder as a skill in Claude, then paste a transcript and ask: "Debrief this call."

All names and companies in the examples are fictional.
