# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### New Features

#### Webhook events

- **Outgoing message events** — new `message:sent`, `message:delivered`, `message:failed`, and `message:cancelled` webhook event types (`WebHookEventType.MessageSent`, `MessageDelivered`, `MessageFailed`, `MessageCancelled`) with matching `WebHookPayload` variants. The legacy `sms:sent`, `sms:delivered`, `sms:failed`, and `sms:cancelled` members are now marked `@deprecated` in favor of the `message:*` names.
- **Data SMS received event** — `sms:data-received` (`WebHookEventType.SmsDataReceived`) with an `SmsDataReceivedPayload` carrying the base64-encoded `data` and `receivedAt` timestamp. Every `WebHookEventType` member now has a corresponding `WebHookPayload` variant.

## [4.0.3] - 2026-11-26

### New Features

- **Device state enum** — `Device.state` reports the device state (`DeviceState.Active` / `DeviceState.Disabled`); absent on servers that do not report it.

### Maintenance

- Dependency updates (`bun-types` bumps).

## [4.0.2] - 2026-10-20

### New Features

- **Device public key** — `Device.publicKey` carries the base64 (NO_WRAP) X.509 SPKI DER public key for E2E encryption, and `Device.keyVersion` tracks key rotation. Both are absent or null for devices without E2E keys.

### Maintenance

- Dependency updates (`bun-types` bumps).

## [4.0.1] - 2026-10-16

### New Features

- **Message state timestamp** — `MessageState.createdAt` reports when a message was created (RFC 3339).

## [4.0.0] - 2026-09-28

### New Features

- **Outgoing MMS** — `Message.mmsMessage` sends an MMS with an optional `subject`, `text`, and base64-encoded `attachments` (`contentType`, `name`, `data`). Unset fields are omitted from the request body.

### Breaking Changes

- **`Message` enforces a single payload** — `Message` is now a union type, so providing more than one of `message`, `textMessage`, `dataMessage`, or `mmsMessage` is a compile-time error instead of a runtime `400`.

## [3.6.1] - 2026-09-22

### Bug Fixes

- **`send()` always transmits `priority`** — messages sent without an explicit priority now include `priority: 0` on the wire instead of omitting the field, matching the other client libraries byte-for-byte.

## [3.6.0] - 2026-08-20

### New Features

#### Message fields
- **Message priority** — `Message.priority` accepts a value in the range `-128..127` (default `0`); values greater than `99` bypass sending limits and delays. Use the exported `MessagePriority` constants (`Minimum`, `Default`, `BypassThreshold`, `Maximum`).
- **Scheduling and expiry** — `Message.validUntil` and `Message.scheduleAt` control how long a message stays valid and when it is delivered. `validUntil` is mutually exclusive with `ttl`, and `scheduleAt` must be in the future and no later than `validUntil`.

#### Message payloads
- **Text message payload** — `Message.textMessage` carries the message text as `{ text: string }`, the preferred replacement for the legacy `message` field.
- **Data message payload** — `Message.dataMessage` sends a binary message as `{ data: string, port: number }` with a base64-encoded payload and destination port.

Exactly one of `message`, `textMessage`, or `dataMessage` must be provided; the server rejects requests with none or more than one of them. The legacy `message` field is deprecated in favor of `textMessage`.

## [3.5.0] - 2026-08-19

### New Features

#### Webhooks
- **Batch webhook events** — `sms:batch:received`, `sms:batch:data-received`, `mms:batch:received`, and `mms:batch:downloaded` payload wrappers (`SmsBatchReceivedPayload`, `SmsBatchDataReceivedPayload`, `MmsBatchReceivedPayload`, `MmsBatchDownloadedPayload`) carry `{ messages: [...] }` lists of the single-event payloads.
- **Typed webhook payloads** — the discriminated `WebHookPayload` union types every event (`SmsReceived`, `SmsDataReceived`, `SystemPing`, `SmsSent`, `SmsDelivered`, `SmsFailed`, `MmsReceived`, `MmsDownloaded`, `SmsCancelled`, and the batch events) against its payload shape; `src/webhooks.ts` is re-exported from the package entry point.

#### Inbox refresh
- **Inbox refresh** — `client.refreshInbox(request)` posts an `InboxRefreshRequest` (`deviceId`, `since`, `until`, optional `messageTypes`, optional `webhookDelivery`). `exportInbox` is deprecated in its favor.

## [3.4.0] - 2026-07-31

### New Features

- **Message cancellation** — `client.cancelMessage(messageId)` cancels a pending message by ID.

## [3.3.0] - 2026-07-29

### New Features

#### Inbox and MMS attachments
- **Inbox listing** — `client.listInboxMessages(options)` lists incoming messages with type, date-range, device, attachment-metadata, and pagination filters.
- **MMS attachment metadata** — `IncomingMessage.attachments` carries `IncomingMessageAttachment` entries (`partId`, `name`, `size`, `contentType`); `client.downloadAttachment(messageId, partId)` downloads the raw bytes.

## [3.2.3] - 2026-07-27

### Maintenance

- Release workflow now updates npm to the latest before publishing (OIDC support).

## [3.2.2] - 2026-07-27

### Maintenance

- Release workflow publishes with `npm publish --provenance`.

## [3.2.1] - 2026-07-26

### Maintenance

- Release workflow action and setup updates (`actions/checkout@v7`, `oven-sh/setup-bun@v2`, `actions/setup-node@v7`); package version is stamped via `npm version` from the tag.

## [3.2.0] - 2026-07-24

### New Features

- **Message listing** — `client.listMessages(options)` lists message states with date-range, state, device, pagination, content-inclusion, and sort filters.

## [3.1.1] - 2026-06-23

### New Features

- **App started webhook event** — `WebHookEventType.AppStarted` (`app:started`) signals that the application has been started.

### Maintenance

- Dependency updates (`bun-types` and `bun-plugin-dts` bumps); workflow permissions fix.

## [3.1.0] - 2025-12-10

### New Features

#### JWT authentication
- **JWT bearer auth** — pass an empty login string with a JWT as the password to authenticate with scoped bearer tokens.
- **Token lifecycle** — `client.generateToken({ scopes, ttl })` mints a scoped token and `client.revokeToken(jti)` revokes one by ID; responses expose `TokenRequest`/`TokenResponse` (`access_token`, `token_type`, `id`, `expires_at`).

### Maintenance

- Release workflow publishes by OIDC; workflow permissions fix; dependency updates.

## [3.0.0] - 2025-06-28

### New Features

- **Expanded API coverage** — device management (`getDevices`, `deleteDevice`), health checks (`getHealth`), inbox export (`exportInbox`), logs (`getLogs`), and settings (`getSettings`, `updateSettings`, `patchSettings`) join `send`/`getState`; `send` accepts a `skipPhoneValidation` option.

### Maintenance

- Tests reworked to real-world fixtures; JSDoc added across the client; `User-Agent` bumped to `android-sms-gateway/3.0`.

## [2.0.1] - 2025-06-25

### Maintenance

- CJS-compatible build output (removed `type: module`, unminified build); `domain` types re-exported from the entry point; README links and contact email updated; stale-issue automation and workflow permissions; dependency updates.

## [2.0.0] - 2024-07-09

### New Features

- **Webhook CRUD** — `getWebhooks`, `registerWebhook`, and `deleteWebhook` list, register, and remove webhooks; the pluggable `HttpClient` gains a `delete` method.

### Maintenance

- Dependency updates; README package-name fix.

## [1.0.2] - 2023-12-11

### New Features

- **Initial client** — `Client.send` and `Client.getState` over a pluggable `HttpClient`, with `Message`/`MessageState` domain types (`ProcessState`, `RecipientState`) and Basic authentication.

### Maintenance

- GitHub Actions CI, Dependabot, and release workflow added; `User-Agent` header fixed; tests updated.
