# ReturnEase: Voice Returns Agent

> Four questions, one clear answer.

## Problem
Return requests follow the same steps each time, and agents repeat the same questions.
![image alt](https://github.com/Kamal-Tenneti-Analyst/ReturnEase-Voice-Returns-Agent/blob/b785556d9a05644959627c4bf5a913d2a65741c2/Screenshot%202026-12-26%20121921.png)
## Solution
An agent in IBM watsonx Orchestrate guides the customer through a return, one question at a time, with voice set up using Deepgram.

## Tools
- IBM watsonx Orchestrate (trial)
- Deepgram API (connected through Orchestrate's voice configuration)

## Return process
1. Ask for the order ID.
2. Ask the reason: Damaged, Wrong item, or No longer needed.
3. Ask if it was delivered within the last 7 days.

| Within 7 days? | Reason | Outcome |
| --- | --- | --- |
| No | Any | The return window has passed |
| Yes | Damaged | Connect to a support agent |
| Yes | Other | Return request noted |

## Test scenarios

| Scenario | Expected | Result |
| --- | --- | --- |
| Damaged, within 7 days | Support agent | Yes |
| No longer needed, older than 7 days | Window passed | Yes |

## Limitations
- Order IDs are not checked against a real system.
- No real return is created and there is no live handover.
- The return policy is made up.
- The rules are written as agent instructions, so replies can vary.
