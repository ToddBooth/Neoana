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

If the approved material contains no such commitment, the assistant should explain the gap and direct the visitor to a person. I use this example to illustrate the handoff I designed. Testing answer quality would require checking both channels for invented promises and inconsistent facts.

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

