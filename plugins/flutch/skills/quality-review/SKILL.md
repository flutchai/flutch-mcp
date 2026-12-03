---
name: quality-review
description: "Measures how well a Flutch agent answers with Quality Control: evaluation criteria, an LLM judge, test cases run on one or more configurations, and scored samples of real conversations. Use when the user wants to test an agent, compare a new prompt or model with the live one before activating it, score last month's conversations, or keep a bad conversation as a regression test."
---

# Quality review

Two kinds of material get the same criteria and the same score from 0 to 100:

- test cases: one customer message each, answered by one configuration on the web channel. Nothing reaches real people. Good for comparing configurations before activating one;
- a sample of real conversations, each scored as a whole. Good for knowing how the agent does with real customers.

## Set up once per agent

1. `acceptance_criteria_list`. If there are none, propose 5 to 10 criteria, one thing each, with a description that says when it applies, for example "if the customer asks about the price, the answer names the exact price". Create them with `acceptance_criteria_create` after the user agrees.
2. `acceptance_judge_list`. If there is no judge, create one with `acceptance_judge_create` and a modelId from `model_search`. Judge calls are paid from the workspace balance: say so before creating it.

## Test answers or compare configurations

3. `acceptance_bucket_list`, or `acceptance_bucket_create` for a new set of tests. Add cases with `acceptance_test_case_batch_create`. Each case is a prompt and an expected result that describes behaviour, for example "names the price and offers a payment link", not a reply word for word.
4. `acceptance_run_tests` with the agentId, the bucketId, the configIds to compare (from `agent_config_list`) and the judgeId. Runs are queued, so this returns a batch, not scores.
5. `acceptance_results` until no cell is queued or running. `configs[].avgLlm` compares the configurations, and `isActive` marks the live one.
6. For a low cell, `acceptance_execution_get` shows the answer and the judge's reasoning per criterion, and `trace_get` shows why the agent answered that way.

## Score real conversations

7. `acceptance_sample_preview` with `period` "30d" and `size` 30 shows how many conversations match. Then `acceptance_sample_create` with the same arguments.
8. `acceptance_judge_run` with the sampleId, then `acceptance_judge_runs` until the run is completed.
9. `acceptance_sample_get`. The average of the random part is the quality estimate; the attention part is picked to show problems. Open the weakest ones with `acceptance_sample_get` and a threadId, and read them with `thread_messages`.
10. A failure worth keeping goes into a bucket with `acceptance_sample_to_test_case`, so the next configuration is checked on it.

## Report

The score of each configuration or the sample's estimate, the three weakest answers with the judge's reasons, and a proposed fix. Activating a configuration is the user's decision.

## Notes

- A judge earns trust after its scores were compared with people's scores on the same material. A large gap usually means a vague criterion description: fix the description, not the scores.
- People score answers in the Flutch console, on the Quality Control tab. These tools record the judge's scores only.
