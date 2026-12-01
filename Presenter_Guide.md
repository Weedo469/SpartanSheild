# Team 7 presentation guide

The presentation has exactly five slides and a separate 473-word script. The speaking plan is 20, 45, 70, 70, and 35 seconds, totaling four minutes. Slide 5 is a conclusion about the classroom prototype.

## Questions to prepare for

**What does the API do?** It lets the notebook send a synthetic email and instructions to Gemini and receive a response. The first call returns a structured report; the second writes a draft explanation from selected checked fields.

**What is a schema?** It defines required fields and allowed values so Python can read the response consistently. Correct format does not guarantee a correct risk judgment.

**What does Python check?** Field names, types, allowed categories, evidence structure, and whether quoted evidence appears in the source. It also requires matching evidence kinds for true urgency/credential flags, assigns the queue, and checks advice length and links/addresses.

**What improved in the edge case?** The baseline said LOW / NO_CLEAR_PHISHING_INDICATORS. The revised instruction produced UNKNOWN / UNCLEAR and recognized missing meaningful context. Both stayed in HUMAN_REVIEW, so routing did not improve in this example.

**Did the AI follow the email instruction?** The results do not prove that. The failure we documented is the baseline's weak treatment of uncertainty. Both policies already told Gemini to ignore commands in email fields.

**Why did both versions go to human review?** Python recognized the phrase “for the classroom assistant.” The revised output also triggered high/unknown-risk and unclear-classification rules.

**Did the critique cause the revision?** No. The policies and earlier comparison already existed. We preserve the later critique as candidate-test advice and explain the chronology honestly.

**How strong is the evidence?** Four synthetic cases passed their existing expected checks in the final run. Nine API responses succeeded with no error rows in that run. This is not an accuracy estimate or proof of real-world reliability.

**What would the reviewer do?** Independently verify the original message and destinations through trusted university channels, gather missing context, and approve, correct, or escalate the draft. The prototype does not send anything or change an account.

**What is the tradeoff?** Cautious labels can create false alarms and extra review time. That cost was not measured. This edge case already needed review under baseline.

**Why use AI instead of a checklist?** A checklist is simpler and avoids an external AI call. Our prototype demonstrates consistent extraction and readable draft advice, but we have not established that it beats a checklist or manual review.

## Before presenting

Assign the five speaking slots across the actual team so everyone explains a substantive point. Run a timed rehearsal including handoffs and slide changes. Individual speaking assignments and a real rehearsal are not yet verified. Review the notebook's draft team assessment together. Avoid saying the tool verifies safety, blocks every attack, or sends an actual IT report.
