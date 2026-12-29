<img src="https://raw.githubusercontent.com/orlin-cc/.github/main/profile/orlin.png" width="64" alt="Orlin">

# Orlin Capability Cloud

**AI tasks under your app’s rules.** An application sends a goal, inputs, a budget and tool permissions. Orlin helps plan the work, select an eligible model and track execution. The application keeps its business rules and decides what to publish.

[Architecture](https://orlin.cc/#architecture) · [Capabilities](https://orlin.cc/#capabilities) · [Test results](https://orlin.cc/#evidence) · [Marqel case study](https://orlin.cc/#marqel)

> **Internal use only.** We build Orlin for [Marqel](https://marqel.shop/), our cross-border commerce application. Multi-step agent execution is in development. The implementation and API are private.

## How an application uses Orlin

<a href="https://orlin.cc/#architecture"><img src="https://raw.githubusercontent.com/orlin-cc/.github/main/profile/architecture.png" width="492" alt="The tenant app sends goals, inputs and limits to Orlin. Cloud Agent, Router and Runtime coordinate access to models and permitted tools. The app receives results, status and usage for review."></a>

| Component | What it does |
| --- | --- |
| [Cloud Agent](https://orlin.cc/#agent) | Turns a brief and acceptance criteria into a plan with permitted tools and stopping conditions. |
| [Intelligent Router](https://orlin.cc/#router) | Filters models by data region, format, context size and quality before comparing cost and latency. Reports why a task stops if no model qualifies. |
| [Agent Runtime](https://orlin.cc/#runtime) | Tracks job events and saved progress within the originating workspace. The app can inspect failures or request cancellation. |

Orlin also reserves budget before model calls, checks tool permissions and validates structured results against the app’s schema.

## Inside Marqel’s UK listing editor

In this [integration design](https://orlin.cc/#marqel), a merchant asks the editor to adapt a canvas tote listing for UK shoppers.

1. **Marqel sets the rules.** Preserve the 12-litre capacity and 60 cm strap length. Leave delivery timing open if the merchant supplied no terms.
2. **Orlin coordinates the task.** Plan the checks, select a model that supports structured output within budget and track the draft.
3. **The merchant reviews the result.** Marqel compares the fields and flags any unsupported delivery promise. The merchant approves publication. Orders, customer records and inventory stay in the storefront.

[Compare development approaches](https://orlin.cc/#development) to see which provider, budget and job controls Marqel can reuse and which tests and decisions stay with its developers.

## What we’ve tested

In local tests with simulated providers, the Router stopped a request when neither model met the region rule. In a separate concurrency test, two of eight requests each reserved 400 units from a shared budget of 1,000. The other six were declined. [Inspect the test conditions and results](https://orlin.cc/#evidence).

[orlin.cc](https://orlin.cc/) · [cao@orlin.cc](mailto:cao@orlin.cc)
