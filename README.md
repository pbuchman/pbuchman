# Piotr Buchman

I’m a software engineer in Kraków. I build tools I use myself. One lets me start a code change from WhatsApp. Another calls my gate from the car.

[pbuchman.com](https://pbuchman.com/) · [LinkedIn](https://www.linkedin.com/in/piotrbuchman/) · [Email](mailto:kontakt@pbuchman.com)

## [SentryBox](https://github.com/pbuchman/sentrybox)

In the demo, [two services report the same TypeError](https://github.com/pbuchman/sentrybox#investigate-a-failing-webhook). The traces point to `processRequest` and `settleInvoice`. The console builds a LogQL query from the request ID of the selected event.

I can still read both traces if the notification endpoint is down. SentryBox takes reports from Sentry SDKs and saves each issue and its pending webhook in one SQLite transaction.

## [IntexuraOS](https://github.com/pbuchman/intexuraos)

If I ask an agent on WhatsApp to open a pull request, I expect a link to it. “Done” doesn’t help me much.

The agent runs in a container on a local worker. A [completion check](https://github.com/pbuchman/intexuraos/blob/7fde14b2eedebb1a7af066a6d6bcc58b042b1aba/docs/services/orchestrator/features.md#verify-every-result-with-deterministic-contracts) flags a missing PR link. If the task is retried, the agent gets the reason. I review the diff and the CI results.

## [Multi Device Context](https://github.com/pbuchman/multi-device-context)

I record a thought on my phone and pick it up on my laptop. If I’m offline, I can play it back while it waits to upload. Once it syncs, I can [hand the conversation to an agent](https://github.com/pbuchman/multi-device-context#agent-handoff) from the command line and get the answer in the same chat.

## [Librus Calendar](https://github.com/pbuchman/librus-calendar)

A school message lists three dates for one activity. I [pick one](https://github.com/pbuchman/librus-calendar/blob/19c3ff25fb1947cdd3e78041d9f281556674686f/docs/demo.md#try-one-offer-with-alternative-dates) to add to Google Calendar.

What if Google saves my choice but the response never arrives? Even after a restart, Librus Calendar looks for the event instead of sending the same request again.

---

## [Dudu Home](https://github.com/pbuchman/dudu-home)

My gate opens with a phone call. I built an Android app for the DUDU7 head unit in my car. It places the call through my phone over Bluetooth. The call gets priority. [Spotify can wait](https://github.com/pbuchman/dudu-home/blob/dcd8b0660dc48702a4031cdb3d22b9fbe8f44e15/app/src/androidTest/java/com/pbuchman/duduhome/GatePriorityChecks.java#L11-L55).

---

**[OpenUsage](https://github.com/robinebers/openusage)** · I added Z.ai usage tracking. In [the review](https://github.com/robinebers/openusage/pull/135#issuecomment-3879526295), I explained why setting an API key shouldn’t require installing another tool.

**[URL Shortener](https://github.com/pbuchman/url-shortener)** · When I revoke a link, [its name stays reserved](https://github.com/pbuchman/url-shortener/blob/2bf08c80071dd2356ce7df96144e6d23763d2cc7/tests/links.test.ts#L68-L76). Nobody can reuse it to redirect a printed QR code.

[Claude Certified Architect – Foundations](https://verify.skilljar.com/c/trqoiwubm28i) · [Valid through June 2, 2027](https://anthropic-partners.skilljar.com/page/faq-certifications#faq-retakes)
