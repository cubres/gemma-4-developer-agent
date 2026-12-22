# A coding agent on Gemma 4

Work on the Kaggle competition [Gemma 4 Developer Agent](https://www.kaggle.com/competitions/gemma-4-developer-agent): an agent that fixes issues in code repositories with a Gemma 4 model. The repository has the agent components, tests and measured experiments.

## Result

Best recorded official score: **0.18**. It uses a public recipe by Wilmer E. Henao (verracodeguacas), whose own score card also showed 0.18, plus a small coverage checkpoint of ours. One run does not show that the checkpoint helps. The leaderboard top on 25 October 2026 was 0.24. [Result and archive proof](bfv5-coverage-2026-10-12/RESULT.md).

## What is here

| Folder | Contents |
|---|---|
| [src/](src), [tests/](tests) | Code locator, repeat recovery and resource planner, with tests |
| [tools/](tools) | [Archive Contract Lab](tools/archive-contract-v1/README.md) and other checkers |
| [docs/](docs) | [Agent components](docs/agent_components.md) and [resource planning](docs/resource_planning.md) |
| [experiments/](experiments), [reproductions/](reproductions) | Experiment reports and rebuilds |
| [journal/](journal) | Strategy notes and lessons |

Working log: the other dated folders, and [docs/LOG.md](docs/LOG.md).

## How to run

```bash
python -m unittest discover -s tests -v
```

Official scoring needs the Kaggle competition environment. Local checks cannot establish a score.

## Credits

The 0.18 recipe is by Wilmer E. Henao. Public notebook: [Gemma and the Shape of Doubt](https://www.kaggle.com/code/prvsiyan/gemma-and-the-shape-of-doubt).

## Licence

Our own code is under the [MIT licence](LICENSE). Folders with their own licence or notice file keep those terms, and so do data, models and code by others.
