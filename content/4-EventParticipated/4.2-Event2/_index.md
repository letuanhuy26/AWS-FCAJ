---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

**September 26, 2026, from 09:00**  
AWS Event Hall, 26th floor of Bitexco Tower, Ho Chi Minh City

## The kickoff and its speakers

The kickoff paired a practical agent design challenge with discussions about generative AI on AWS and cloud careers. Thien Lu and Phong Pham joined from the FCAJ program team, and Truong Bui represented CMC Global as Tech Lead. The Q&A covered certifications and Buildrathon participation. Attendees could also speak with recruiters and meet potential teammates.

## What the assistant should be able to do

CMC Global used everyday support tasks to show where design decisions arise. Answering an employee's policy question requires an approved reference. Opening a ticket adds identity, permissions, required fields and a chance for the employee to review the submission. Those requirements determine which tools and documents the assistant needs and when it should hand work back to IT.

For a small IT support prototype, the model interprets the request, the knowledge base supplies policy excerpts, and a dedicated tool accepts a category, title and description. The application validates the request, records the employee's confirmation and stores the ticket ID after submission. Keeping that state gives the application a way to handle retries without creating a second ticket. Incomplete requests can prompt a targeted question, while privileged requests and repeated tool failures can be referred to IT.

## How to diagnose a wrong answer

The mini challenge combined prompt design and retrieval-augmented generation on AWS. If the assistant gives the kickoff duration when asked about the full season, inspect the retrieved excerpt first. An excerpt about the kickoff points to a problem in document labels or retrieval. An excerpt with the full program dates points to how the model was instructed to interpret it.

Use the same questions after each revision:

| Test case | Expected behavior |
| --- | --- |
| A question about the length of the season | Find the season announcement and support the answer with that source |
| A question asking how long the event lasts | Ask whether the user means the kickoff or the season |
| A question about the maximum team size when the announcement omits it | Say the source lacks that detail and direct the user to the organizers |

Keeping the original question, excerpt and answer together also gives teammates and mentors something specific to review.

## Operating cost and application to project work

A policy lookup can often use one model call. Requests that compare policies or depend on ambiguous context may justify a more capable model. Give each request a token, tool-call, retry and runtime budget. Reuse stable lookup results only within the appropriate access scope and refresh them when documents change. Compare configurations on the same examples and track accuracy, latency and cost per correctly completed request.

The session also connected project work to AI-DLC, Amazon Q Developer and Kiro. An example workflow is to write acceptance criteria before a change, use the tools for drafting and testing, and record the reasoning behind review decisions. A small support prototype makes that process concrete and supplies a technical example to discuss in career conversations.

## Event gallery

![Attendees by the kickoff poster](/images/4-Event/Event-2/1.1.jpg)

![Participants at the kickoff](/images/4-Event/Event-2/1.2.jpg)

![View from inside the event hall](/images/4-Event/Event-2/1.3.jpg)

![Buildrathon kickoff group photo](/images/4-Event/Event-2/1.4.jpg)

![Audience during the kickoff](/images/4-Event/Event-2/1.5.jpg)
