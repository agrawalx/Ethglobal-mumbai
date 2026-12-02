# GPU Pool documentation

## Use or operate a pool

| Task | Guide |
| --- | --- |
| Connect a coding client | [OpenCode](guides/opencode.md) |
| Configure a local deployment | [Environment setup](guides/environment.md) |
| Create a pool or join one from the web app | [Provider onboarding](guides/provider-onboarding.md) |
| Start a pool through coordinator-managed SSH | [Pool kickstart](guides/pool-kickstart.md) |
| Run the integration demo and compare results | [Live demo runbook](guides/live-demo-runbook.md) |

## Understand the implementation

The [specification](architecture/spec.md) defines expected behavior. The [high-level design](architecture/hld.md) explains the components and their responsibilities. For commands, implementation milestones and environment variables, start with the [engineering handoff](engineering/handoff.md).

The [batching measurements](engineering/batching-handoff.md) and [30B model notes](engineering/moe-30b-handoff.md) cover multi-machine inference. The [research folder](research/) covers hardware setup, scheduler design, failover and campus deployment feasibility.
