# Neoana Assistant · One AI agent for staff and visitors

I built a company assistant that answers staff in Gemini Enterprise and visitors on a public website. Both channels use the same private agent and approved company material. The website can request an answer without holding the model key.

[**Explore the Neoana Assistant architecture in Claude**](https://claude.ai/artifact/R1LfohjKt88Uwy3g96eHXD)

To try the assistant, choose **Open the agent chat website** in the design. Ask “What is the Teardown?” and follow up with “How can I contact Neoana?”

## Cloud services and vendors

**9 cloud services across 2 vendors · Google Cloud (8) and OpenAI (1).** Google Cloud connects the staff and visitor channels to one private agent. OpenAI generates the replies.

| Vendor | Count | Services |
|---|---:|---|
| Google Cloud | 8 | Cloud Run, Gemini Enterprise, IAM, Secret Manager, Firestore, Cloud Build, Artifact Registry, Cloud Logging |
| OpenAI | 1 | Responses API |

The count covers the documented production configuration. The agent also supports Anthropic Claude and Google Gemini as alternative models. Those options and optional OpenAI file search are excluded.

## What happens when a customer asks for a promise?

> Can you guarantee a custom delivery date?

The approved material gives no guarantee. The assistant should explain the gap and direct the visitor to a person who can confirm a date. I use three scenarios to review this design.

| Scenario | What I would check |
|---|---|
| A visitor asks about a service | The website passes its own identity to the private agent. The browser receives the answer without a model key. |
| An employee asks for contact details | Both channels use the same approved facts, even if the wording differs. |
| Either user asks for an unsupported guarantee | The response avoids invented dates and offers a human contact. |

These are design expectations. The service tests below cover routing and access controls. Evaluating factual consistency requires comparing actual replies from both channels.

## One codebase, two Cloud Run services

Cloud Build produces one container image. I deploy it twice with different identities and permissions.

| Service | Responsibility |
|---|---|
| Public chat website | Accepts visitor questions, reserves budget and sends the private agent a Google-signed identity token. |
| Private agent | Receives Agent2Agent requests from the website and Gemini Enterprise, uses approved content and calls the model. |

The private agent calls OpenAI and is the only service that can read the model key in Secret Manager. Firestore keeps the daily spending record across web service restarts. I added a credential check before deployment and a second check on the compiled browser widget and source map.

## What I verified

The December 2026 offline suite passed **147 tests** across 134 backend tests and 13 widget tests. The checks include whether the website works without a model key, whether agent errors expose internal details and whether concurrent requests can exceed the remaining budget.

I also tested the deployment check with a synthetic credential. Both deployment scripts stopped before contacting Google Cloud. These checks cover service behavior and release controls. They do not measure conversational accuracy.

## Where I reused the design

I adapted the same public-to-private service boundary for [AgiUni Tutor](https://github.com/ToddBooth/AgiUni). I replaced company material with course documents and added line-level citations so students can verify the advice.

