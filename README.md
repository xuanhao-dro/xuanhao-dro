## Xuanhao Cui

I work at an AI startup. My research interests center on **context and human attention** in teams that work with AI agents.

### A question I’m exploring

What changes when every team has an agent that can follow work around the clock, but people’s attention is still limited?

Imagine a launch moves from Friday to Monday. The engineering team’s agent sees no reason to move Thursday’s tests. The support team’s agent notices a Friday email that tells customers the feature is already live. Should it pause the email, alert the author, or wait?

Both agents saw the same announcement. I study what each can decide from its own context, what they need to share, and when to bring in a person.

### Open source

I contribute to [QM](https://github.com/yc-software/qm), an agent harness for teams, by reproducing reliability problems. I use synthetic conversations and local PostgreSQL tests to compare what the system stores, what the model sees, and what runs next.

- [Memory recall](https://github.com/yc-software/qm/issues/5573) — A database timeout gave the model the same notice as a deleted fact.
- [Stopping a goal](https://github.com/yc-software/qm/issues/5575) — A completion check that finished after the user pressed Stop could still close the goal.
- [Event delivery](https://github.com/yc-software/qm/issues/5572) — A single transient Gmail error could leave a queued batch unprocessed.
- [Model fallback](https://github.com/yc-software/qm/issues/5576) — An inherited reasoning setting could prevent the backup model from receiving a request.
