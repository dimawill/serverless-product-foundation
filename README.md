# Serverless product foundation — notes API

A deployable, deliberately small AWS CDK TypeScript proof of concept for a multi-user notes REST API. This is infrastructure and backend code, **not a hosted demo**; no performance, security audit, or cost measurements have been made.

![Serverless notes API architecture](images/serverless-foundation.svg)

## Architecture

```mermaid
flowchart LR
    U[Client / CLI] -->|sign up, confirm, sign in| C[Cognito User Pool]
    C -->|ID JWT| U
    U -->|HTTPS + Bearer ID JWT| A[API Gateway REST API<br/>Cognito authorizer / throttling]
    A --> L[Lambda Node.js 22<br/>CRUD notes]
    L -->|USER#sub + NOTE#id| D[(DynamoDB on-demand<br/>PITR)]
    A --> CW[CloudWatch access logs / 5xx alarm]
    L --> CW
    A --> X[X-Ray tracing]
    L --> X
    D --> P[PITR backup]
```

- Cognito self-sign-up with verified email, 12+ character password policy, no client secret for the CLI. The API Gateway Cognito authorizer checks the **ID token**; do not send an access token to these methods.
- REST API exposes `GET/POST /notes` and `GET/PUT/DELETE /notes/{id}`; request body is `{ "title": "...", "content": "..." }`. IDs are UUIDv4, title 1–120 characters, content at most 10,000 characters. `GET /notes` returns up to 50 records plus an optional `nextToken` (use as `?nextToken=...`). Only the caller's `sub` determines the partition key; no user key is accepted from input. Pagination token is not signed but cannot switch partitions; treat it as an opaque cursor, not authorization.
- DynamoDB uses on-demand billing, AWS-managed key encryption, PITR, and composite keys `pk=USER#<JWT sub>`, `sk=NOTE#<UUID>`. The Lambda execution role is granted table-level CRUD and X-Ray permissions; there is no broad DynamoDB policy. Lambda log group has configured retention (7 days dev, 30 days prod), REST API access logs omit headers/body, execution data traces are off. API 5xx and Lambda errors each have an alarm; add your own SNS/incident-action destination before treating these as paging alerts.
- Stage `dev`: 5 req/s, burst 10; teardown destros table and pool. Stage `prod`: 50 req/s, burst 100, table deletion protection and table/pool retain policies. CloudWatch logs still destroy on teardown. These are **account-level API throttling targets**, not per-user quotas. Cognito self-sign-up may be inappropriate for public production without abuse prevention. Regional WAFv2 is intentionally not created; attach a WebACL to the REST API stage if required and budgeted.

## Prerequisites and deploy

Node.js 22 for building (Lambda runtime is Node.js 22), npm, AWS CLI v2, curl, jq, AWS credentials with CDK bootstrap and deployment permissions, and an email account you can verify. Deploy only into an account/region you control. CDK bootstrap may incur charges (e.g. S3 storage); never check in credentials.
