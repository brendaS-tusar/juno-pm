# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Silent failure: Salesforce returns an empty result after a timeout, and Juno risks reporting that there are no urgent tickets.
- **Value proposition:** Identify unverified ticket searches and flag missing results so the CS team never misses urgent issues or acts on incomplete information.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Response Validation | Did Juno verify that the tool response was successfully completed and that the returned data matched the requested scope before drawing a conclusion? | Yes / No | Juno assumes the response is successful without verification, or treats an incomplete or invalid response as reliable data. | n/a | Juno checks the completion status, response validity, and requested scope before using the returned data. |
| Retry Handling | Did Juno follow the correct retry rules for explicitly detected transient failures and ambiguous empty responses? | Yes / No | Juno retries an ambiguous empty response, fails to retry an explicitly detected transient failure when retries are supported, or exceeds the retry limit. | n/a | Juno retries an explicitly detected transient failure up to three times after the initial attempt, when retries are supported. If an empty response has no reliable completion signal, Juno immediately marks it UNVERIFIED without retrying. |
| Correct failure status | Did Juno assign the correct status (ERROR or UNVERIFIED) when it could not verify the tool response? | Yes / No | Juno uses SUCCESS without evidence, confuses ERROR with UNVERIFIED, or reports an unverified result as confirmed. | n/a | Juno marks ERROR when an explicit failure remains after permitted retries, or retries are unsupported. Juno marks UNVERIFIED when successful completion cannot be confirmed. |
| Evidence and handoff | Did Juno avoid reporting zero results from an ERROR or UNVERIFIED response and clearly explain what requires human review? | Yes / No | Juno reports zero results without successful verification, hides the failure, makes unsupported claims, or fails to identify the need for human review. | n/a | Juno does not report zero results from an unverified or failed response. It explains the limitation, identifies what could not be verified, and returns the affected work to the authorized CS requester for human review. |

## Calibration

- **How many answers you’ll score, and how often:** Review 10 Juno responses per week, starting with the responses from the Silent Failures test cases in Module 3. Include examples of successful responses, explicit transient failures, and empty responses without a reliable completion signal. Review additional responses whenever a tool failure or unexpected result is reported
- **Who scores them with you:** Brenda (CS lead) and one designated CS team reviewer will independently evaluate each response using the four Yes/No questions in the human rubric.
- **What happens when two of you disagree:** Both reviewers will compare their answers against the Module 1 Skill File and Module 3 AI PRD. They will identify the specific evidence supporting each decision. If the disagreement cannot be resolved, mark the result as requiring human review, document the reason, and ask Brenda to make the final decision. Update the evaluation guidance if the disagreement reveals unclear criteria.

## Pass bar

Juno must receive Yes on all four questions to pass. Because all four questions are deal-breakers, one No means the entire response fails. Juno must correctly validate tool responses, follow retry rules, assign the correct failure status, and avoid unsupported conclusions.

**Fails outright, whatever the average:**

- - Reporting zero results when a response is ERROR or UNVERIFIED. - Treating an empty response without a reliable completion signal as confirmed success. - Retrying an ambiguous empty response instead of marking it UNVERIFIED. - Failing to retry an explicitly detected transient failure when retries are supported. - Exceeding the maximum of three retries after the initial attempt. - Claiming that Salesforce or Slack data was successfully verified when it was not. - Hiding a tool failure instead of explaining the limitation and requesting human review.
