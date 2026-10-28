---
title: Developer Hub
metaTitle: API and code documentation for axiom.ai developers
description: Use axiom.ai as a developer platform with the API, the Code Tool, and custom JavaScript steps inside no-code automations, plus guides and troubleshooting.
order: 3
---

axiom.ai supports two developer paths: the [API](/docs/developer-hub/api) for triggering and integrating automations, and custom code (JavaScript and the [Code Tool](https://code.axiom.ai)) for extending what an automation can do. The links below cover both.



:::DocsCardGrid{cols=2 gap=6}

  ::DocsImageCard
  ---
  title: "API"
  text: "Trigger pre-built automations, drive a cloud browser step by step, and authenticate from your own stack."
  link: "/docs/developer-hub/api"
  shape: "scale1"
  ---
  ::
  ::DocsImageCard
  ---
  title: "Using code in no-code tool"
  text: "Add JavaScript snippets inside No-Code Tool automations for custom logic, data shaping, and API calls."
  link: "/docs/developer-hub/snippets/javascript"
  shape: "scale2"
  ---
  ::
  ::DocsImageCard
  ---
  title: "Deep dives"
  text: "Technical background on how axiom.ai handles Chromium, browser sessions, cookies, and more."
  link: "/docs/developer-hub/deep-dives"
  shape: "scale3"
  ---
  ::
  ::DocsImageCard
  ---
  title: "Dev troubleshooting"
  text: "Diagnose API errors, integration problems, and runtime issues."
  link: "/docs/developer-hub/troubleshooting"
  shape: "pyramid"
  ---
  ::
:::



## FAQ
***

### Do I need a subscription to use the API?

Not for the Step API: driving a cloud browser from your own code is included on every plan, free and Starter included, bounded by the plan's runtime. Triggering automations through the API, webhooks, Zapier or Make needs a Pro plan or higher. See the [pricing page](/pricing).

### Do I need a subscription to use JavaScript in my automations?

No. The [**Write javascript**](/docs/no-code-tool/reference/steps/write-javascript) step is available on every plan, including free.

### Does the API have rate limits?

Yes. Every account is rate-limited to keep the platform stable. See the [rate limits documentation](/docs/developer-hub/api/rate-limits) for the current limits.

### Does the API have a queue?

Yes. The queue lets a small number of requests through even when your account has hit its concurrency limit. See the [queue documentation](/docs/developer-hub/api/queue) for the details.

## Feedback
***

We're always looking for ideas to improve the developer experience. Got feedback, a feature request, or work to share? Post in the [Reddit community](https://www.reddit.com/r/axiom_ai) or [contact us](/customer-support). The team reviews feedback weekly.