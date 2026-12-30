# Aswin Ram Kalugasala Moorthy

**AI systems engineer · Agent evaluation, search and reliability**

I design experiments around two questions. Can an agent recover safely after a failure? Does a faster model still make the right decision?

My independent engineering work began in September 2026. I design the systems, choose the tools and plan the experiments. I use AI assistants extensively for research, implementation and coordination, including most of my Python and all of my Rust and TypeScript coding.

Available **1 February 2027** for Chennai, Bengaluru and India-remote roles. Currently in Chicago and relocating to India in January.

[LinkedIn](https://www.linkedin.com/in/aswin-ram-km/) · [Hugging Face](https://huggingface.co/Zer0-Null) · [ORCID](https://orcid.org/0009-0009-9505-3546) · [Alchemarch proofbook](https://github.com/Aswin-Ram-K/alchemarch-proofbook)

## Two engineering decisions in 48 seconds

| Can a passing check go stale? | Did a faster model make better decisions? |
|---|---|
| [![Watch a 24-second demonstration of revision checks](https://raw.githubusercontent.com/Aswin-Ram-K/alchemarch-proofbook/main/media/review.png)](https://github.com/Aswin-Ram-K/alchemarch-proofbook/blob/main/media/review.mp4) | [![Watch a 24-second comparison of base and adapter performance](media/reflex.png)](https://github.com/Aswin-Ram-K/Aswin-Ram-K/blob/main/media/reflex.mp4) |
| Change a request after verification and watch an earlier approval become unusable. [Run the public Python example](https://github.com/Aswin-Ram-K/alchemarch-proofbook#revision-bound-review). | On 64 paired cases, median latency fell from 2,983 to 1,144 ms. Accepted decisions fell from 42 to 37. [Inspect the model card](https://huggingface.co/Zer0-Null/qwen3.5-4b-reflex-lora-r32). |

The Alchemarch example uses fictional data. The private implementation stays private. The Reflex comparison covers one run, with no statistically established overall difference. Stateful recovery dropped from 8/8 to 0/8, so I would retest it before considering deployment.

## Merged upstream changes

| Failure mode | Merged contribution |
|---|---|
| A rate limit on one model could block other models. | [billion-context #5696](https://github.com/ranxianglei/billion-context/pull/5696) scopes the hold to the affected model while preserving account-wide limits. The PR records 60 focused tests and a live integration check that remained unverified. |
| Browser crashes could disappear inside a passing test run. | [worldmonitor #8549](https://github.com/koala73/worldmonitor/pull/8549) counts crashes across the run. The PR documents 32 unit tests for the reporter. |
| A Playwright error could occur outside any individual test. | [CTRF reporter #100](https://github.com/ctrf-io/playwright-ctrf-json-reporter/pull/100) captures run-level errors in the JSON report. |

## Research you can check

These are independent preprints. Each has an accompanying public record with data and verification tools.

| Question | Paper | Materials |
|---|---|---|
| Does replaying a record reproduce a model decision? | [Replay study](https://doi.org/10.20944/preprints202610.2119.v1) | [Zenodo](https://doi.org/10.5281/zenodo.23483304) |
| What happens when file-read decisions are batched? | [Batching study](https://doi.org/10.20944/preprints202610.1993.v1) | [Zenodo](https://doi.org/10.5281/zenodo.23485733) |
| How does the choice of baseline affect an encoder comparison? | [Encoder study](https://doi.org/10.20944/preprints202610.1992.v1) | [Zenodo](https://doi.org/10.5281/zenodo.23482311) |

More public work includes [terminal agent coordination](https://github.com/Aswin-Ram-K/herder-agent-orchestration) and [multimodal preprocessing](https://github.com/Aswin-Ram-K/yt-extract). I welcome technical walkthroughs of the public examples.
