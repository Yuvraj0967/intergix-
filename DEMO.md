# Integrix judge walkthrough

Download [Integrix.html](https://github.com/Yuvraj0967/intergix-/raw/refs/heads/main/Integrix.html) and double-click the saved file. Use PAY-142 and Reset issue before each presentation. The demo runs the transfer engine with fictional Jira records and simulated identities. No external service is needed.

**0:00–0:30** Asha completed development and Ravi owns review. Read the comments. The original plan allowed three retries, and the requirement now says five.

**0:30–1:05** Show Maya's QA brief. The timeout matches. The retry count conflicts. Open the policy explanation to show why Highest priority triggers Strict review.

**1:05–1:45** Select **Review as Maya**. Acceptance is disabled. Select **Return with reason**, then **Return to sender**. The reason is editable.

**1:45–2:20** Switch to Ravi. Choose **Edit handoff**. Replace Expected value 3 with 5. Send for review, review as Maya, then **Accept & take ownership**. Both claims now match.

**2:20–3:05** Select **Set retry limit to 7**. One of two claims changes. Maya keeps ownership. The human acknowledgement remains visible while the retry evidence conflicts.

**3:05–3:30** Select **View receipt**. The accepted count remains 5. Export receipts to show the original snapshot and operation ID. To reverify, open Prepare next handoff and submit a new revision with the updated value to another recipient.

To continue the relay after the requirement changes, choose **Prepare next handoff**, select **Security** and **Neel Mehta**, update the retry claim to **7**, and send. Review as Neel and accept. Repeat with **Release** and **Leena Das**. The timeline now shows all five people. The earlier QA receipt still records five retries.

For Standard review select WEB-28 and change the duration to a different value before sending. The recipient must explicitly acknowledge the warning. DOC-7 shows Quick assignment without acknowledgement. Both use the same evidence checks.

## Live integrations

See START-HERE.md for local Jira setup. Use only authorized development accounts and disposable test data. For Superlinked, put SIE_API_KEY in the ignored .env.local and run `node --env-file=.env.local sie-check.js` or use Compare sample retries in the local Jira panel. Only two fixed sample sentences are submitted. No Jira content is sent. A high similarity score cannot establish matching counts.

No real Jira, Forge, Rovo or SIE result is implied by the sample demo. Do not present these sample outcomes as measured productivity improvements.

## Live Jira test results

[Download the narrated replay](https://github.com/Yuvraj0967/intergix-/raw/refs/heads/main/demo/Integrix-presentation.mp4). The video reconstructs an automated demo from the recorded events and evidence. It uses synthetic narration and hides account details.

Two test accounts used the local runner against Jira Cloud on IGX-1. PAY-142 is the equivalent offline example.

| Check | Observed result |
| --- | --- |
| Strict review | The engine rejected acceptance of 3 retries against a requirement of 5. The timeout matched. |
| Return and revision | The QA account returned the handoff. The sender corrected the claim to 5 and resubmitted. |
| Assignment | The QA account accepted. An independent Jira read confirmed the new assignee. |
| Drift | Changing the requirement to 7 flagged only the retry claim. The timeout stayed at 30 seconds, QA retained ownership and the original receipt still recorded 5. |

A separate Superlinked comparison of two synthetic sentences returned 0.9359 cosine similarity. The exact retry counts still conflicted. These results cover one controlled example. They do not establish production reliability or a native Forge deployment.
