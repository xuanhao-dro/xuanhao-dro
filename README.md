## Xuanhao Cui

I’m interested in the reliability of AI agents that work with teams over long periods.

Suppose a team moves a release to Friday. On the next turn, the agent can’t retrieve that message. **How can it tell whether the decision changed or the lookup failed?**

I explore questions like this in [QM](https://github.com/yc-software/qm), an open-source agent harness for teams. I use synthetic conversations and local PostgreSQL tests to compare what the system stores, what the model sees, and what runs next.

### Selected bug reports

- [Memory recall](https://github.com/yc-software/qm/issues/5573) — A database timeout gave the model the same notice as a deleted fact.
- [Stopping a goal](https://github.com/yc-software/qm/issues/5575) — A completion check that finished after the user pressed Stop could still close the goal.
- [Event delivery](https://github.com/yc-software/qm/issues/5572) — A single transient Gmail error could leave a queued batch unprocessed.
- [Model fallback](https://github.com/yc-software/qm/issues/5576) — An inherited reasoning setting could prevent the backup model from receiving a request.
