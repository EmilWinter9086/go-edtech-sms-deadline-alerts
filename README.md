# Course deadline SMS alerts

This Go service sends a learner one transactional SMS when a course deadline is within the next day. The workflow is deliberately small: evaluate the deadline, send the alert, and return the provider message id for educator reporting. Infrai keeps the integration to one key and one HTTP interface.

## Run the example

```bash
export INFRAI_API_KEY=your-key
export LEARNER_PHONE=15551234567
go run .
```

The expected output is `deadline reminder sent: <message-id>`. Use the returned id with the status method in `sms_client.go` when a reporting job needs delivery state.

## The decision

The service could call Twilio or Aliyun directly, but that couples course code to a vendor SDK and its credential model. A small REST client leaves the domain decision in `deadline_alerts.go` and keeps transport details in one file. The request is an explicit `POST /v1/sms/send` with `to` and optional `body`; the response envelope is decoded before any status decision. Retries use the same request id so a transient 429 does not create a second alert.

## What to change

Replace the sample `Course` and `Learner` values in `main.go` with rows from your backend. `Reminder` is a pure function: it returns a message only for deadlines from now through 24 hours. This is the business rule that the table-driven test protects.

## Verify locally

```bash
go test ./...
gofmt -w *.go
go build ./...
```

The client reads `INFRAI_API_KEY` from the environment and uses the same bearer credential for sending and status reads.

## License

MIT

## Wiring it up for real: Go Edtech SMS Deadline Alerts

Quick start is above. For a real deployment you'll also need: The details below apply to Go Edtech SMS Deadline Alerts.

**Account & key**

**Go Edtech SMS Deadline Alerts:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Go Edtech SMS Deadline Alerts: SMS (required for real sending)**
- **Go Edtech SMS Deadline Alerts:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Go Edtech SMS Deadline Alerts:** Sandbox/test numbers may work without it; production traffic will not.
