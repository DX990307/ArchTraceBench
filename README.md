# ArchTraceBench

Project page: https://dx990307.github.io/ArchTraceBench/

**Status: work in progress.** This repository is a placeholder. The tasks, traces, tools and scoring scripts
will be released here.

ArchTraceBench is a benchmark of computer architecture simulator traces. It asks whether an LLM agent can find
what limits the performance of a simulated computer system by reading the simulator's traces.

- A **task** is one workload on the system of one published architecture paper, run in a cycle-level simulator.
- The **agent gets** the system's configuration, a few short trace windows of the run, a list of hardware
  components, and read-only tools to query the traces. It cannot rerun the simulator.
- The **agent answers** with a ranked list of the components that limit the run. For each one it names which part
  of the component is the problem and how much it matters.
- The **answer key is measured.** For every task, the simulation is rerun once for each limit, with that limit
  relaxed, and the change in run time is recorded. No answer is written by a person or a model.

The first release is built on the multi-GPU simulator [MGPUSim](https://github.com/sarchlab/mgpusim). The task
format does not depend on the simulator, and more simulators are planned.

## Planned contents

- Task definitions and trace windows
- The trace tools that the agent uses
- The scoring scripts
- The simulator changes needed to reproduce the traces and the key

## Contributors

- Daoxuan Xu

## License

MIT. See [LICENSE](LICENSE).
