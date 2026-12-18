# Piotr Buchman

I’m a software engineer in Kraków. I build tools I use myself. IntexuraOS lets me start a code change from WhatsApp. Librus Calendar helps me figure out what the school wants me to put on my calendar.

[pbuchman.com](https://pbuchman.com/) · [LinkedIn](https://www.linkedin.com/in/piotrbuchman/) · [Email](mailto:kontakt@pbuchman.com)

## [SentryBox](https://github.com/pbuchman/sentrybox)

Two services report the same `TypeError`. Which one broke, in which release, and where should I start reading the code?

SentryBox separates errors by service and stores redacted diagnostics in SQLite. It records the issue and queues its webhook in one transaction. If the queue write fails, both roll back. If the receiver is down, the issue is already there to investigate.

[Follow a sample failure](https://github.com/pbuchman/sentrybox#investigate-a-failing-webhook) · [Read the rollback test](https://github.com/pbuchman/sentrybox/blob/e75ae639f77a464798919b2ac34f5de7a87c463f/apps/server/src/storage/issue-repository.test.ts#L267-L289)

## [IntexuraOS](https://github.com/pbuchman/intexuraos)

I decide what counts as done before the agent starts coding. A local worker runs the task in an isolated container. A separate verifier checks the structured response and flags a missing pull request link when one is required. I still review the diff and the CI results.

[See the completion checks](https://github.com/pbuchman/intexuraos/blob/7fde14b2eedebb1a7af066a6d6bcc58b042b1aba/workers/orchestrator/src/services/completion-verifier.ts#L51-L105) · [Inspect a pull request](https://github.com/pbuchman/intexuraos/pull/2558/files)

## [Multi Device Context](https://github.com/pbuchman/multi-device-context)

I record a thought on my phone, even without a signal. I can play it back immediately. A local queue keeps the same message ID across retries. After sync, I can hand the conversation to an agent via the CLI and get the answer in the same chat.

[See the CLI handoff](https://github.com/pbuchman/multi-device-context#agent-handoff) · [Read the offline queue test](https://github.com/pbuchman/multi-device-context/blob/31898693a73922956b4ca03fca885c09ca0a7316/apps/web/src/outbox.test.ts#L122-L141)

## [Librus Calendar](https://github.com/pbuchman/librus-calendar)

Three dates for one school activity should give me one choice. I can pick a date or decline the whole offer. If Google Calendar saves the event but the reply never arrives, the app records the uncertain outcome in SQLite. Even after a restart, it checks the calendar instead of repeating the write.

[Try the offline demo](https://github.com/pbuchman/librus-calendar/blob/19c3ff25fb1947cdd3e78041d9f281556674686f/docs/demo.md) · [Read the timeout test](https://github.com/pbuchman/librus-calendar/blob/19c3ff25fb1947cdd3e78041d9f281556674686f/tests/test_direct_worker.py#L237-L251)

---

**[OpenUsage](https://github.com/robinebers/openusage/pull/135)** · I added Z.ai usage tracking and simplified API key setup after [feedback from the maintainer](https://github.com/robinebers/openusage/pull/135#issuecomment-3879526295).

**[URL Shortener](https://github.com/pbuchman/url-shortener)** · When I revoke a link, its [name stays reserved](https://github.com/pbuchman/url-shortener/blob/2bf08c80071dd2356ce7df96144e6d23763d2cc7/tests/links.test.ts#L68-L76) so a printed QR code can’t be reassigned to a new destination.

[Claude Certified Architect – Foundations](https://verify.skilljar.com/c/trqoiwubm28i) · [Valid through June 2, 2027](https://anthropic-partners.skilljar.com/page/faq-certifications#faq-retakes)
