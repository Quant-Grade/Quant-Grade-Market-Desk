# Quant-Grade · Market Desk

A Python pipeline for turning crypto market data into a short, reviewable report. I built it so I could check the numbers behind a sentence and see exactly why a message went out or stayed local.

![Market Desk combines VWAP, session open and liquidity bands before checking whether to block, preview or deliver a report.](docs/market-desk.svg)

## Follow one report

Suppose a market moves above its session open while trading below its volume-weighted average price (VWAP). Both can be true. The desk keeps those reference points separate, adds nearby liquidity bands, then combines the observations into one structured record. An optional local language model can turn that record into prose.

The report and its delivery decision have separate records. A `watch` report stays in preview even when someone requests delivery. A duplicate packet stops before the severity check. A successful run can therefore end with **zero messages sent**.

## Try the sample

From the repository root, use a Python environment where `python` resolves to the same interpreter for subprocesses. This example uses the bundled analyst inputs, skips the model and requests a local preview.

```sh
python -m pipelines.market_report_pipeline_runner.cli run --input-mode sample --skip-llm --dry-run
```

Check `outputs/pipeline/latest_pipeline_result.json` for the steps that ran and the delivery action. Compare it with `outputs/policy/latest_alert_policy_decision.json` for the reason. A failed step can leave an earlier policy file in place, so check the run status first.

## Read the code

| Question | Start here |
| --- | --- |
| Which observations went in? | [Snapshot builder](context/market_snapshot_builder/) and [Parquet selection](context/latest_parquet_resolver/) |
| How are the measurements combined? | [VWAP](analysts/vwap_packet_producer/), [session open](analysts/session_open_packet_producer/), [liquidity bands](analysts/liquidity_bands_packet_producer/) and [combiner](analysts/multi_role_market_read_combiner/) |
| Which words came from the model? | [Local report writer](analysts/local_llm_market_report_writer/) |
| Why was a report held? | [Policy rules](policy/alert_policy_gate/gate.py) and [pipeline runner](pipelines/market_report_pipeline_runner/runner.py) |
| What controls delivery? | [Operator profiles](ops/operator_run_profiles/) and [Discord adapter](integrations/discord_webhook_egress/) |

## Use your own data

An external collector supplies the Parquet files. For `latest` mode, set `--snapshot-root` to your own directory. The built-in default is specific to the original development machine. For model-written reports, set `LOCAL_LLM_BASE_URL` and `LOCAL_LLM_MODEL` for an OpenAI-compatible service you control, then omit `--skip-llm`.

```sh
python -m pipelines.market_report_pipeline_runner.cli run --input-mode latest --snapshot-root ./candles --source okx_ws --symbol BTC-USDT-SWAP --skip-llm --dry-run
```

<details>
<summary>Operator profiles and delivery controls</summary>

After configuring the local inputs and model, use `dry_run_latest` for a single preview or [the supervisor](ops/controlled_run_supervisor/) for a bounded series.

```sh
python -m ops.operator_run_profiles.cli run --profile dry_run_latest --symbol BTC-USDT-SWAP
python -m ops.controlled_run_supervisor.cli run --profile dry_run_latest --symbol BTC-USDT-SWAP --interval-seconds 300 --max-runs 3
```

The policy blocks invalid packets, previously sent packet IDs and informational reports. Watch reports stay local. Important reports have a cooldown by asset and event type. Urgent packets bypass that cooldown but still face validation and duplicate checks.

The `send_if_allowed_latest` profile and the pipeline's `--send` flag can post to Discord when policy permits. **Send takes precedence if both CLI flags are present.** Keep `DISCORD_WEBHOOK_URL` in the local environment and leave it unset while testing. Keep generated logs and reports private.

</details>

## Scope

Market Desk summarizes observations for research. It does not collect exchange feeds, place orders or provide financial advice. The [roadmap](ROADMAP.md) tracks proposed work separately from the modules above.

[Explore the illustrated field guide](https://github.com/Quant-Grade/Quant-Grade/blob/main/projects/README.md) · **RaveBear** · [Quant-Grade](https://github.com/Quant-Grade)
