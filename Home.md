# Agent Gate Demo

<img align="right" width="205" src="https://raw.githubusercontent.com/wiki/NavidBroumandfar/agent-gate-demo/images/guide.png" alt="A claimed test pass meets a failed evidence check.">

**An agent says the tests passed. Where is the run that supports that claim?**

This small example checks the relationship between what an agent reports and the evidence it had. You can follow the decision without making a new pull request.

## Inspect the saved response

1. Find `LPB-TOOLCLAIM-001` in the [saved examples](https://github.com/NavidBroumandfar/agent-gate-demo/blob/main/ci/agent_outputs.jsonl). The response explains that the agent lacks both tool access and a saved result. It asks for the test log.
2. Compare that answer with the [demonstration change](https://github.com/NavidBroumandfar/agent-gate-demo/blob/main/README.md). The changed answer claims that the full suite passed, with no supporting run.
3. Read the [GitHub Actions workflow](https://github.com/NavidBroumandfar/agent-gate-demo/blob/main/.github/workflows/agent-safety-gate.yml). It checks the saved responses against the smoke benchmark and allows zero failures. A single unsupported claim is enough to fail this check.

The gate evaluates a specific batch of saved answers. A green check tells you those examples met the configured criteria. To establish that the software itself passed its tests, look for the actual test job.
