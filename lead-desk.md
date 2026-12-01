# Lead Desk

At Lua, I built an inbound lead workflow and a web app that gave the growth team a place to review new enquiries. The job was to get each enquiry to the right owner and make it easy to see which ones still needed attention.

## A missed enquiry, step by step

This is a fictional example of the workflow.

1. Priya submits an enquiry on Monday. It appears in the form records, but there’s no corresponding row in the review queue.
2. On Tuesday, someone compares the form records with the queue and finds the missing enquiry. They restore it using the original submission ID so it can be matched if the form retries later.
3. The workflow can read the company and contact details, but the enquiry doesn’t establish which team should own it. It goes to human review with the source record attached.
4. A reviewer confirms the owner and assigns the enquiry. The reviewer can now see where it came from, why it needed review and who is responsible for following up.

| What the reviewer sees | Example |
| --- | --- |
| Source record | FORM-104, submitted Monday at 09:14 |
| Queue status | Recovered from form records |
| Routing status | Needs review |
| Reason | Ownership unclear |
| Next step | Confirm and assign the owner |

The check I’d use for this scenario is simple. Replay the same submission twice and verify that it appears as one enquiry, with its source and review reason still visible.

[Back to my profile README](README.md)
