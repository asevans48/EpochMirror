# runner

The backend process that sits next to a model and executes it. The server starts one runner per job on the chosen compute target: a local process, a container, a virtual machine or cloud compute. The runner connects back to the server and takes commands.

Everything that must be in the same process as the model is here: stepping, inspection, snapshots, structural edits, training and prediction.

## Components

**Entrance**

| Module | Owns |
|---|---|
| [agent](agent/README.md) | The connection to the server: commands in, events out |

**Core**

| Module | Owns |
|---|---|
| [kernel](kernel/README.md) | Run lifecycle, cursor, stepping, breakpoints, detail profiles |
| [probes](probes/README.md) | Reading, summarising, watching and overwriting values |
| [timeline](timeline/README.md) | Snapshots, rewind, branches, lineage records |
| [surgery](surgery/README.md) | Structural edits, including head replacement |
| [training](training/README.md) | Training, pretraining and fine-tuning; data; evaluation; export |
| [bridge](bridge/README.md) | Lockstep comparison, grafting, activation injection |
| [chains](chains/README.md) | Chains of models |
| [online](online/README.md) | Online learning layers |
| [serving](serving/README.md) | Predictions and chat on a loaded model |
| [evaluation](evaluation/README.md) | Measures, diagnostic data, feature importance, explanations |

**Foundation**

| Module | Owns |
|---|---|
| [graph](graph/README.md) | Model graph and addressing |
| [frameworks](frameworks/README.md) | Adapters for PyTorch, classic machine learning libraries and others |
| [builders](builders/README.md) | Model templates, model spec, LLM architecture, tokeniser training |
| [storage](storage/README.md) | Local snapshot cache and transfer to the artifact store |
| [data](data/README.md) | Reading data, splits, profiles, drift, fitted preprocessing |

## Rules

- `agent` is the only way in from outside. Core modules do not know whether a command came from a person, a pipeline or the tuner.
- Core depends on foundation, never the reverse.
- Only `frameworks` imports a machine learning framework.
- A runner can hold more than one model. Models that interact at the level of weights or activations (a chain, a graft, a lockstep comparison) are in the same runner.
- The same runner works on every compute target. Nothing in it knows which target it is on.

## Status

Not started.
