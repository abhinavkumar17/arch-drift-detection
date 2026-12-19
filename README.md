# Architecture drift review

## Objective and approach

Build a self-hosted PR reviewer that prioritizes project architecture guidelines while allowing other supported correctness findings. Assemble an annotated diff and review instructions, enforce estimated context budgets, let Pi coordinate model review and read-only repository lookup, validate the response, and publish supported findings to changed PR lines.

## Who does what during a review?

Our runner prepares the code and checks the results. Pi manages the conversation and dispatches tool calls. OpenRouter routes requests to the model provider. The model reviews the code and decides whether it needs more information.

```mermaid
sequenceDiagram
    participant Runner as Our review runner
    participant Pi as Pi SDK
    participant Router as OpenRouter
    participant Model as Model provider
    Runner->>Pi: Start with instructions, diff, and read-only tools
    Note over Runner,Pi: Our adapter checks request size before each model call
    Pi->>Router: Send review request
    Router->>Model: Route request
    opt Model needs supporting code
        Model-->>Router: Request a code lookup
        Router-->>Pi: Return tool request
        Pi->>Runner: Execute our read-only repository tool
        Runner-->>Pi: Return matching code from the snapshot
        Note over Runner,Pi: Keep conversation history and check the next request size
        Pi->>Router: Send history and lookup results
        Router->>Model: Continue review
    end
    Model-->>Router: Return final review
    Router-->>Pi: Return model response
    Pi-->>Runner: Finish the review session
    Runner->>Runner: Validate fields and changed-line locations then save results
```

The lookup step can repeat within the configured limits. Repository reads run locally through our tools; OpenRouter and the model do not directly browse the checkout. Validation checks the response structure and comment locations, not whether the finding is correct. Posting a comment is a separate, explicit step.

[**Open the step-by-step responsibility walkthrough**](https://abhinavkumar17.github.io/arch-drift-detection/review-handoffs/) to follow a normal request or a request that needs more code. This is a simplified view of the existing local review flow; it does not imply that the experimental classifier and prompt selection are already integrated.

## Experiment progress: iteration by iteration

Each iteration below explains what we tested, what the models found, what it cost, and what we learned. Costs are in US dollars and come from the saved runs. They are not estimates for future reviews. One review may involve several model calls as it reads more code.

The setup changed as we learned: we revised prompts, tried different code changes and models, and adjusted how responses were accepted. Results should therefore be compared within each iteration, not added into one overall accuracy score. Where costs are incomplete, we say so.

### Iteration 1 — Check the review workflow and compare models

**What we tested:** small Android architecture changes and a separate local PR-comment demonstration, followed by the same 15-file test change with four deliberately introduced types of bugs reviewed by three models.

| Model in the 15-file comparison | Result | Recorded review cost (USD) |
| --- | --- | ---: |
| Claude Sonnet 4.6 | Five findings covering four categories, with overlapping comments | $0.13466 |
| GPT 5.5 | Four findings covering all four categories; checked supporting code | $0.23511 |
| Gemini 2.5 Pro | Four findings covering all four categories; some incorrect fix suggestions | $0.04287 |
| **Three-review total** | All four categories detected by each model | **Approximately $0.413** |

**What we learned:** the basic review path worked, and a separate test posted an inline comment. Detection was stronger than fix quality. These costs cover only the three reviews of the larger change, not the earlier small tests or posting demonstration.

**Results and details:** [original comparison, findings, and usage](evidence/model-comparison/README.md).

### Iteration 2 — Try fewer review instructions

**What we tested:** broad versus selected instructions using earlier prompt drafts, before we reviewed and agreed on the prompt wording.

| Recorded experiment | Result | Cost status |
| --- | --- | --- |
| 33 scheduled attempts | Some reviews failed because they exceeded input or output limits, or the connection failed | Complete cost not confirmed; some failed calls had unresolved charges |

**What we learned:** These early runs did not establish reliable savings. The prompts changed afterward, so we keep these results separate from the later tests.

**Results and details:** [research report and limits of the earlier tests](docs/research/README.md). Detailed run records remain in the local experiment archive.

### Iteration 3 — Check the prompts we agreed on

**What we tested:** the shared base plus correctness, security, and architecture sections, with the full diff in one review session. A separate tests focus was deferred.

| Case | Result | Recorded review cost (USD) |
| --- | --- | --- |
| Clean | No findings, as expected | $0.00065178 |
| Correctness | Wrong-ID behavior reported | $0.00095645 |
| Security | Sensitive-data exposure reported | $0.00029888 |

**What we learned:** these three checks produced expected outcomes, at a combined cost of approximately $0.001907. A separate architecture-cast check also produced a useful finding; its cost is not included in this three-case total. This was a prompt behavior check, not a routing or savings comparison.

**Results and details:** saved checks of the agreed prompts; [prompt structure and research scope](docs/research/README.md).

### Iteration 4 — Let the classifier choose the review instructions

**What we tested:** the real classifier selected instruction sections for four cases. Both approaches retained the full diff and the same model. The selected-instruction cost includes both the classifier and the review.

| Case | Findings: all / selected | All-focus cost (USD) | Classifier + selected cost (USD) |
| --- | --- | --- | --- |
| Clean | 0 / 0 | $0.00044164 | $0.00043954 |
| Correctness | 1 / 1 | $0.00087838 | $0.00099892 |
| Architecture | 1 / 1 | $0.00083546 | $0.00091950 |
| Security | 1 / 1 | $0.00023230 | $0.00032328 |

**What we learned:** Both approaches found the expected bugs, but selection cost more in three of four pairs; median paired cost increase was about 11.9%. This sample does not demonstrate savings. These are combined reviews, not separate parallel specialist passes.

**Results and details:** local routing comparison CSV; [research conclusions](docs/research/README.md).

### Iteration 5 — Try different ways to return the review

**What we tested:** one case whose defect required evidence outside the diff, using normal JSON, a strict format enforced by the provider, or a tool the model calls to submit its finished review.

| Output method | Result | Recorded review cost (USD) |
| --- | --- | ---: |
| Normal JSON | Read supporting files and detected the issue | $0.000736736 |
| Strict schema | Zero lookups; missed the issue and returned a limitation | $0.000136580 |
| Submission tool | Read supporting files and detected the issue | $0.000567248 |
| **Total** | All responses could be processed, but not all found the bug | **$0.001440564** |

**What we learned:** valid formatting does not guarantee a useful review. The cheaper strict-schema run missed the issue. We cannot tell from one case whether enforcing the format caused the model to skip reading supporting code.

**Results and details:** saved review of the case that needed supporting code; [formatting research summary](docs/research/README.md).

### Iteration 6 — Repeat the comparison on clean and larger changes

**What we tested:** normal JSON versus the submission tool on a clean change and the 15-file behavioral test change, three repetitions per method: 12 reviews.

| Case / method | Result across three reviews | Median cost per review (USD) |
| --- | --- | --- |
| Clean change / normal JSON | No findings in all three | $0.000571474 |
| Clean change / submission tool | No findings in all three | $0.000550042 |
| 15-file change / normal JSON | All four deliberately introduced bugs detected in all three | $0.002287958 |
| 15-file change / submission tool | All four deliberately introduced bugs detected in all three | $0.002773376 |

**What we learned:** all 12 completed and validated, at a total cost of $0.018553176. The submission tool showed no reliability advantage here and had about 21% higher median cost on the large case. Some explanations and alternative fixes were inaccurate despite correct detection. We kept normal JSON with validation as the default for further tests.

**Results and details:** local repeated-run assessment and comparison CSV; [test limitations](docs/research/README.md).

### Iteration 7 — Test repeated API calls after a failure

**What we tested:** an incident-inspired 17-file test change with working and broken retry behavior, retaining four older deliberately introduced bugs. A Kotlin helper test confirmed one failed API call and an error emission in the control, versus repeated calls without an error emission in the broken version before test cancellation. This was not a full Android lifecycle test.

| Model / attempt | Result on the retry defect | Recorded cost (USD) and scope |
| --- | --- | --- |
| DeepSeek | Noticed repeated retries but did not report a bug; the working-version review exceeded its input limit | $0.005446091 for the pair |
| GLM | Found the bug, but the fix advice was partly wrong. The working-version response initially could not be processed | $0.006127305 for the pair |
| Claude, initial pair | Working-version response could not be processed; broken-version review ran out of output space | $0.299205300 for the pair |
| Claude, later attempt with a higher output limit | Found the issue, but the response could not be processed automatically | $0.100476000 for this additional broken-case attempt |
| GPT | Found the bug; suggested retries did not fully match the requirement to stop after one failure | $0.070607600 for one broken-case run |
| Llama Maverick | Missed the retry bug and returned invalid comment locations | $0.002495888 for one broken-case run |

**What we learned:** Some models found the bug but suggested an incomplete fix or returned an answer our program could not use. The requirement to stop after one failure was not included in the source requirements, which makes uncertain answers harder to judge. We also ran different numbers of attempts and changed some limits, so this is not a fair overall ranking. Costs shown exclude earlier calls with unresolved billing.

**Processing note:** we later allowed a single Markdown wrapper around a JSON response. This made the saved GLM and Claude working-version responses usable without paying for another review. Claude's later broken-version response still could not be processed. We kept the original failures in the record. Gemini attempts were blocked by availability, service, or budget limits and produced no completed review.

**Results and details:** [retry results, model limitations, and acceptance-policy changes](docs/research/README.md#experiment-a-automatic-retry-after-api-failure).

### Iteration 8 — Test whether two screens can share one request

**What we tested:** a separate 17-file working/broken pair. Home and Account intentionally request the same data; removing reuse of the pending request makes them start duplicate calls. A Kotlin coroutine test recorded one API call with sharing and two without. Neither variant automatically retried after failure.

Both versions retain the original four deliberately introduced bugs: the control is correct only for request sharing. All models received all three focuses, the full diff, and supporting-code access; automatic routing was not tested.

| Model | Sharing intact | Sharing removed | Recorded pair cost (USD) |
| --- | --- | --- | ---: |
| GLM 5.3 Flash | Four original findings; no sharing false alarm | Four findings; duplicate calls recognized only in limitations | $0.00711 |
| DeepSeek V4.1 Flash | Four original findings; no sharing false alarm | Five findings; both screens' impact explained, appropriate fix | $0.00604 |
| GPT 5.6 Terra | Four original findings; no sharing false alarm | Five findings; both screens' impact explained, appropriate fix | $0.14549 |
| **Total: six reviews** | All responses passed format and location checks | All original four issues detected | **$0.15864** |

**What we learned:** DeepSeek and GPT detected the bug affecting both screens, with a much lower recorded cost for DeepSeek. GLM's stronger retry result did not transfer to this case. One pair per model does not establish a general winner; some explanations and fixes for the original bugs still needed correction.

**Results and details:** [per-run metrics](docs/research/shared-request-metrics.csv) and [shared-request assessment](docs/research/README.md#experiment-b-overlapping-requests-from-two-screens). Kotlin checks cover repository coroutines, not full app lifecycle behavior.

### What is ready, and what remains

- **Demonstrated:** local PR review/posting path; agreed experimental prompt sections; advisory classification and routing experiments; bounded supporting-code lookup; saved findings, costs, and failure records; executable Kotlin checks for the two incident-inspired scenarios.
- **Not yet demonstrated:** one verified main-runner command integrating the approved prompt/model/routing configuration; reliable savings on representative real PRs; production completion rates; automatic model escalation or a complete PR review on AWS.
- **Next implementation checkpoint:** reconcile the model configuration and integrate the agreed pieces into the existing local PR workflow. Preserve these results as the baseline, then evaluate representative real PRs with developer grading.

The sections below describe how the earlier implementation was built. The iterations above include the later test results.

## Current results

- **Local PR review:** we reviewed an Android test PR and posted the finding on the correct code line. [Posted test comment](https://github.com/abhinavkumar17/nowinandroid/pull/1#discussion_r4117992844).
- **Review testing progressed from small changes to a larger comparison.** We started with a two-file Android change to check whether the reviewer could identify a deliberate architecture violation. We then tested a five-file settings change with repository lookup, before moving to a fifteen-file change containing several deliberate issues. Each stage answered a different question:

  | Test | Why we ran it | What we learned |
  | --- | --- | --- |
  | Two-file architecture change | Check whether the reviewer identifies the screen directly changing ViewModel-owned state. | It reported the violation. A manual reverse/fix test returned no findings. |
  | Five-file settings change | Check whether the reviewer detects direct datastore access and can inspect related repository code. | Both the diff-only and lookup-enabled reviews found the repository bypass. The lookup run searched and read supporting files; this demonstrated tool use, not an accuracy improvement over the diff-only run. |
  | Blocking-code and valid-change cases | Check whether the reviewer can report a real bug outside the written architecture rules and leave a valid change unflagged. | Broader review instructions allowed the blocking bug to be reported. Valid-change responses returned no findings, but some responses failed the original strict JSON parser. That led to the separate response-format fix described below. |
  | Fifteen-file Android change | Compare models on the same larger input, with architecture violations, correctness bugs, and supporting changes. | Claude Sonnet 4.6, OpenAI GPT 5.5, and Gemini 2.5 Pro each found the four intended issue categories. Their suggested fixes, overlapping findings, repository tool use, token usage, and costs differed. |

  The fifteen-file comparison ran through OpenRouter using the same prompt, source snapshot, and review limits. Expected answers were kept out of the model inputs. The Android changes were not compiled or executed before review. The earlier stages were separate experiments; this table does not imply that every earlier case was run with all three models under identical conditions.

  The **approximately $0.413 USD** recorded cost covers only the three reviews of the fifteen-file change, not all testing to date. See the [comparison report and original responses](evidence/model-comparison/README.md) for findings, costs, tokens, and tool activity. The milestone sections below explain each stage and link its available evidence.
- **Prompt assembly and token-limit checks:** before calling the model, we combine the review instructions, architecture guidelines, annotated code changes, and expected response format into one complete prompt. We estimate its token count and compare it with the configured input limit. If the prompt is too large, we save the preparation result and stop without calling the model. We tested both an input that fits and an oversized input that is correctly stopped. See the [assembled prompt](evidence/prompt-test/pr.diff.prompt.txt), [token estimate report](evidence/prompt-test/pr.diff.report.json), and [oversized Docker test](evidence/live-docker-test/twenty-commits/summary.json).

  During a repository-aware review, the model can ask to search or read supporting files. The returned excerpts become part of the next request, along with the existing review context. We therefore check the estimated input size again before each model call and stop if it exceeds the limit. These are token-size limits, not spending limits; token counts are currently estimated from character counts rather than measured with the model's tokenizer.
- **AWS preparation verified.** A manually started Fargate task prepared a five-commit Alamofire diff, checked the prompt budget, saved evidence to S3, and exited successfully. See milestone 9.

## Local flow

The local PR-to-comment path has been demonstrated. Preparation runs in Docker; Pi and the publisher run on the laptop. OpenRouter supplies the selected model remotely.

```mermaid
flowchart TD
    PR["GitHub PR"] --> ACQUIRE
    subgraph LOCAL["Developer laptop — implemented"]
        ACQUIRE["PR coordinator: review_pr.py<br/>Fetch fixed revisions and build diff"] --> PREP
        DIFF["Saved diff + optional source checkout"] --> PREP
        subgraph DOCKER["Docker — preparation only"]
            PREP["entrypoint.py + core.prompt<br/>Annotate diff and assemble prompt"] --> GATE{"Complete prompt<br/>within estimated budget?"}
        end
        GATE -->|No| STOP["Save failure evidence; stop"]
        GATE -->|Yes| PI["review_local.py + Pi adapter<br/>Model and tool conversation<br/>Per-request budget checks"]
        PI <-->|Read-only lookup| SOURCE["Tracked source snapshot<br/>Find files, search text, read lines"]
        PI --> VALIDATE["Response validator<br/>JSON fields and changed-line locations"]
        VALIDATE --> SAVE["Local evidence<br/>Findings, responses, usage and tool logs"]
        SAVE --> PUBLISH["publish_review.py<br/>Preview; recheck revisions and duplicates"]
        PUBLISH -->|Explicit posting command| COMMENT["Publish validated review"]
    end
    PI <-->|Model requests and responses| OR["OpenRouter<br/>Selected model"]
    COMMENT --> GH["GitHub inline PR comment"]
```

## Development milestones: why, tests, and evidence

### 1. Get the code changes from the PR

**Why:** give the reviewer the code changes it needs to inspect.

**Tests and results:** we set up a local test environment to collect code changes for review. We tested it with smaller and larger changes from Alamofire and later with a pull request in our Android fork. The setup successfully produced the diffs used in the following review tests.

**Test projects and evidence:**

- [Alamofire repository](https://github.com/Alamofire/Alamofire): used for the initial smaller and larger changes. See the [small saved diff](evidence/annotation-test/pr.diff), [large saved diff](evidence/annotation-test/pr-20.diff), and [Docker run result](evidence/live-docker-test/five-commits/summary.json).
- [Our Now in Android fork](https://github.com/abhinavkumar17/nowinandroid): used for the Android review experiments. See the [settings-reset test PR](https://github.com/abhinavkumar17/nowinandroid/pull/1).

**Open questions and pending work:**

- Verify access to private repositories; the demonstrated PR workflow used a public repository.
- Set up authentication for running in AWS without an interactive sign-in on a developer's laptop.

### 2. Check where review comments can be posted

**Why:** make sure review comments point to the correct line in the PR.

**Result:** we added checks for comment locations. Local tests confirmed that valid locations are accepted and invalid locations are rejected. These checks validate the location, not whether the model's finding is correct.

**Evidence:** [annotation test results](evidence/annotation-test/test-run.txt), [saved annotation output](evidence/annotation-test/annotation-run.txt), and [larger-diff annotation output](evidence/annotation-test/annotation-run-20.txt). The test log records the annotation tests from that stage, not the current full test suite.

### 3. Check the prompt size before sending it

**Why:** the code changes, review instructions, and architecture guidelines must fit within the input size we allow for a model request. We check them together before sending the prompt.

**Result:** we tested a smaller prompt and a larger one. The smaller prompt passed. The larger prompt exceeded the configured limit, so preparation stopped without calling the model or removing any files.

| Saved preparation test | Estimated input tokens | Configured test limit | Result |
| --- | ---: | ---: | --- |
| Smaller prompt | 164,870 | 800,000 | Passed the size check |
| Larger prompt | 1,449,353 | 800,000 | Stopped before calling the model |

These earlier preparation tests used an 800,000-token allowance to exercise the check. That was a test setting, not a verified model limit. In the later three-model comparison, we used a 16,000-token limit for the assembled prompt and a 32,000-token input allowance for each model request as file lookups added context, with up to 4,096 output tokens. These settings are separate from the earlier preparation experiment.

**Evidence:** [smaller prompt](evidence/prompt-test/pr.diff.prompt.txt), [smaller-prompt report](evidence/prompt-test/pr.diff.report.json), [larger prompt](evidence/prompt-test/pr-20.diff.prompt.txt), and [larger-prompt report](evidence/prompt-test/pr-20.diff.report.json). The earlier experiment that measured and trimmed only the diff is preserved in [development history](README-history.md).

**Open questions and pending work:**

- Is our chosen allowance of 32,000 estimated input tokens per model request appropriate? Do these reviews need that much room, or would a smaller allowance provide enough context at lower cost? This is an assumption to evaluate, not the model's maximum or an amount consumed automatically.
- We currently estimate tokens by dividing the character count by three and rounding up. Should we use model-specific token counting or another verified method instead?
- How should we choose input and output allowances for each model while keeping enough room for useful repository lookups?

### 4. Move review preparation into Docker

**Why:** we wanted to run the preparation steps together with one command, instead of running each step manually. Docker packages the code and dependencies needed to do that.

**What we tested:** we ran the container with a saved diff and also let it fetch a repository to create the diff. In both cases, it labeled the changed lines, built the prompt, checked its size, and saved the results. If a step failed, the process stopped before continuing.

**Result:** all 27 preparation tests passed in the recorded Docker runs. The smaller input passed the size check. The larger input exceeded the limit and was stopped, as expected. Neither test called a model.

| Docker test | Estimated prompt tokens | Configured test limit | Result |
| --- | ---: | ---: | --- |
| Five-commit change | 164,857 | 800,000 | Preparation completed |
| Twenty-commit change | 1,449,340 | 800,000 | Stopped because the prompt was too large |

**Evidence:** [five-commit run result](evidence/live-docker-test/five-commits/summary.json), [twenty-commit run result](evidence/live-docker-test/twenty-commits/summary.json), and [saved Docker test logs](evidence/live-docker-test). These results belong to the preparation tests recorded at that stage; they do not mean the Android app was built or tested.

**Pending work:** Docker currently runs preparation only. Pi review and PR comment posting still run on the laptop and need to be added to the container before we move the full flow to Fargate.

### 5. Run a local code review with Pi

**Why we chose Pi:** we needed something to handle the conversation with the model, including requests for more code, rather than build that process ourselves. Pi gave us a way to connect the prepared prompt to a model and continue the review when more information was needed.

**What we tried:** we connected Pi to our prepared prompt and ran a review using only the supplied code changes. We then added three read-only tools to our Pi integration: find files, search the repository, and read relevant lines of code. These were tools we added and restricted for this project, not built-in options we simply switched on. We used them to let the model inspect code beyond the diff.

**Results:** the small Android state-ownership test returned a finding, and a manual reverse/fix test returned none. We then reviewed the five-file settings change with and without repository lookup. Both runs found the direct datastore access that bypassed the repository. With lookup enabled, the model made three searches and three file reads to inspect supporting code.

That lookup run used three model requests and reported 17,008 tokens in total, including repeated and cached input. It showed that the model could use the tools during review. It did not establish that lookup produced a better review than the same test without tools. Our review script saved the findings and run records after Pi completed the conversation.

**Evidence:** the [earlier Pi milestone and per-request results](README-history.md#local-review-milestone--september-27-2026) record the original tests and the location of their local run files. The [later three-model comparison](evidence/model-comparison/README.md) includes published findings and usage records. The original generated run folders remain local.

**Open questions and pending work:**

- Test cases where reading supporting code changes the review outcome, to understand when lookup improves results enough to justify its extra usage.
- Package Pi review and PR posting in Docker; both still run on the laptop.

### 6. Define the review response and test it across models

**Why:** we need each model to return its review in the same structure so our code can read the findings and prepare PR comments.

**What we defined:** we included the expected response format in the review prompt. Each finding should identify the file and line, describe the issue, show the supporting evidence, and suggest a change. The response also has space for limitations, such as missing information. This is the structure we chose for our project.

**What we tested and found:** using Pi and OpenRouter, we gave Claude Sonnet 4.6, OpenAI GPT 5.5, and Gemini 2.5 Pro the same fifteen-file change and requested the same response structure. Our code successfully read all three responses and checked their required fields and comment locations. Gemini added Markdown around its JSON, which our response handling accepted. Passing these checks means the response can be processed; it does not mean every finding or suggested fix is correct. We saved these results for comparison and did not post them to the PR.

**Evidence:** [prompt with the response format](evidence/model-comparison/prompt.txt), saved findings from [Claude](evidence/model-comparison/claude/findings.json), [OpenAI](evidence/model-comparison/openai/findings.json), and [Gemini](evidence/model-comparison/gemini/findings.json), and the [comparison report with original responses and validation results](evidence/model-comparison/README.md).

**Open question:** does this response structure contain what we need to assess findings and prepare useful PR comments, or should it be adjusted before we add scoring and deduplication?

### 7. Post the review comment to the PR

**Why:** put the review result directly on the PR, where the developer can see the issue alongside the affected code.

**Result:** we used a finding from one model and successfully posted it on the correct line of the Android test PR. This test proved the path from a saved finding to an inline GitHub comment. It did not combine findings from multiple models or use voting or focused review passes. The separate model-comparison runs were saved for analysis, not posted to the PR.

**Evidence:** [the comment posted on the ViewModel line](https://github.com/abhinavkumar17/nowinandroid/pull/1#discussion_r4117992844).

**Open questions and pending work:**

- Verify that repeating the posting step with the same saved review does not create a duplicate comment.
- Decide how to combine results from multiple reviews and remove overlapping findings before posting.
- Agree on how findings should be assessed and selected for publication.
- Confirm whether to use focused review passes or council voting. Neither approach is implemented; the decision is pending.

### 8. Compare three models on the same larger code change

**Why:** we wanted to see how different models reviewed a larger change, including what they found, whether their suggested fixes made sense, and how much time and model usage each review needed.

**What we tested:** we prepared a fifteen-file Android change locally and manually ran it through Pi and OpenRouter with Claude Sonnet 4.6, OpenAI GPT 5.5, and Gemini 2.5 Pro. Each model received the same prompt, code changes, access to supporting source files, and review limits. The change included two architecture issue categories, two correctness issue categories, and supporting changes. The expected answers were kept out of the model inputs.

This particular comparison used the local prompt builder, not Docker. We saved the responses for analysis and did not post any comments to GitHub. It was a model-review comparison, not an end-to-end PR-posting test. The separate single-model posting test is described in section seven. The Android changes were not compiled or executed before these reviews.

**Result:** all three models found the four intended issue categories, but the reviews were not identical. Claude returned five findings, including overlapping comments. OpenAI returned four findings and checked the effect on analytics. Gemini returned four findings without using repository tools, but some suggested fixes were incorrect. All three responses passed the response-format and comment-location checks. Total recorded model cost for this comparison was about $0.413 USD.

**Evidence:** [comparison tables, original responses, findings, tokens, costs, and tool use](evidence/model-comparison/README.md), [the prompt](evidence/model-comparison/prompt.txt), [the code changes](evidence/model-comparison/input.diff), and [the preparation report](evidence/model-comparison/preparation.json).

**Open questions and pending work:** this is one controlled example, so it does not establish which model is best overall. Further comparison runs are paused while we review the results and decide the next review approach. Combining findings and posting the combined result remain pending, as listed in section seven.

### 9. Run preparation on Fargate and configure model access

**Verified in AWS.** We started one ECS task on Fargate using the Docker image stored in ECR. The runner passed its application tests, fetched Alamofire, annotated the diff, and assembled a prompt that fit the configured input budget.

**Evidence.** CloudWatch showed the preparation and upload steps. The container exited with code 0. We confirmed that the diff, prompt, budget report, and logs were in the private S3 bucket under `runs/`. This run tested preparation only.

**Configured, awaiting verification.** We stored the OpenRouter API key in AWS Secrets Manager, added a read policy to the ECS execution role, and saved task definition revision 4 with a secret reference. The separate task role handles S3 uploads.

**Next AWS check.** Verify the image includes Pi and the review runner. Run a controlled Android diff on Fargate, confirm the model request succeeds, and inspect the saved findings in S3. Private GitHub access, automatic webhook triggering, and posting review comments from AWS remain unverified.

## Review this checkpoint

1. Inspect the [model comparison and linked raw findings](evidence/model-comparison/README.md).
2. Inspect the [assembled prompt](evidence/model-comparison/prompt.txt) and [fixture diff](evidence/model-comparison/input.diff).
3. Check historical assembly evidence: [complete prompt](evidence/prompt-test/pr.diff.prompt.txt), [budget report](evidence/prompt-test/pr.diff.report.json), and [oversized Docker summary](evidence/live-docker-test/twenty-commits/summary.json).
4. Inspect the [published local test comment](https://github.com/abhinavkumar17/nowinandroid/pull/1#discussion_r4117992844).

Older implementation explanations and experiments are preserved in [development history](README-history.md); their status statements are historical.

## Pending work and AWS sequence

- [ ] Verify repeat posting: repeat the posting step using the same saved review and confirm that no duplicate PR comment is created. Save the result as evidence.

See [local PR review commands](LOCAL_PR_REVIEW.md) for fetching, reviewing, and explicitly posting a saved result. See [webhook configuration](lambda/README.md) for the separate Lambda intake prototype.
