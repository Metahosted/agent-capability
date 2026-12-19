# On Request: conformance check

A check of an A2A agent against the [On Request extension](../), draft 0.3.

```
python3 check.py https://<host>/.well-known/agent-card.json           # the Agent Card
python3 check.py https://<host>/.well-known/agent-card.json --live    # and the agent's replies
python3 check.py CARD --live --ask service-pricing "What does a cremation cost?"
```

Python 3, standard library only. `CARD` is a URL or a local file. The exit status is 0 when no check fails.

## What it checks

**The Agent Card:** OR-3.1 to OR-3.8. OR-3.9 (no on-request value in skill text) is a warning only, raised when skill text holds something that looks like an amount.

**The agent's replies** (`--live`), for each listed skill not opened to assistants, asked as a client acting for no one:

- the agent replies without an error, and gives the person-facing address in its text (OR-5.3);
- the reply object is where §6.2 puts it, with the right `status`, `skillId` and `personEntry` (OR-6.1, §6.1);
- the URI is in the message's `extensions` array, and the activation is echoed (§4; echo is a SHOULD, so a warning);
- a task, where there is one, ends in the state §6.2 gives;
- in a partial reply (a task whose Artifacts carry the public part), no Artifact carries a reply object (§6.2);
- a `reason`, where sent: at most 400 characters, no address, email or telephone number (OR-6.5), the same words in the reply text (OR-6.6);
- the same question, without activating the extension, still gets a referral in the text (OR-5.1, OR-6.2);
- a `skillId` the card does not list gets no error (OR-5.4d).

Each live question is the skill's first example in the card unless `--ask` gives one. Pick a question that asks for the on-request information itself. Every message id sent starts with `conformance-`, so an operator can tell these calls apart in its logs.

## What it does not check

- Whether a reply, a skill text or a `reason` contains the value referred (OR-3.9, OR-6.5). Only someone who knows the operator's own information can tell.
- Whether `personEntry` is on an origin the operator controls (OR-3.4).
- Whether `reason` words were generated or reworded by a model (OR-6.6).
- Skills with `assistantAccess: true`: the claim rules (OR-5.4 to OR-5.4c) and the action conditions (OR-5.6). Planned for a later version.
- Clients. The client rules (OR-6.3, OR-6.4, OR-6.7, OR-6.8) are not tested. OR-6.8, showing a partial reply's referral with its Artifacts, needs a test client.

A pass shows the declaration and the structured replies follow the draft. It does not show the agent withholds what it should.

## Licence

Apache 2.0, as the rest of this repository.
