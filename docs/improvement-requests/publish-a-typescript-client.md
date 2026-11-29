---
type: Improvement Request
title: Publish a TypeScript client generated from Shōmei's OpenAPI document
description: Publish shomei-ts-client, generated from docs/api/openapi.json with the openapi-typescript-client Seihou module, so Madoguchi can read the signed-in account through a typed client.
timestamp: "2026-11-29T05:30:00Z"
generated:
  by: process:claude-code
  at: "2026-11-29T05:30:00Z"
requestId: IR-6
status: proposed
origin: mori://shinzui/madoguchi/plans/8-consume-the-owners-published-typescript-clients-through-a-runtime-bridge
acceptanceCriteria:
  - id: AC-1
    statement: A shomei-ts-client repository is generated from Shōmei's docs/api/openapi.json with mori://shinzui/seihou-modules/templates/openapi-typescript-client, and records the Shōmei revision it was generated from (openapi-source.json).
    verification: Read openapi-source.json in the client; its commit names a Shōmei revision whose docs/api/openapi.json blob matches.
  - id: AC-2
    statement: The client exposes GET /v1/auth/me returning UserResponse, through make({ baseUrl, fetch, headers }) with an injectable fetch, and every call result exposes the literal HTTP status.
    verification: Call the operation with a stub fetch and narrow on status 200 and 401.
  - id: AC-3
    statement: A clean checkout builds an archive with bun install --frozen-lockfile, bun run generate, bun run build and npm pack, and generate leaves the tree clean.
    verification: Run the commands in a fresh clone and check git status.
links:
  - mori://shinzui/madoguchi/adr/0002-consume-owner-published-typescript-clients
---

# Publish a TypeScript client generated from Shōmei's OpenAPI document

## Context

Madoguchi, Kikan's GraphQL gateway, calls every owner through the TypeScript client the owner
publishes (Madoguchi ADR 0002). Meibo and Kawa published theirs on 2026-11-28. Shōmei has none, so
Madoguchi cannot read the signed-in account (`viewer`) from Shōmei, and its proof-of-concept gate
(reading from a real owner) and first schema slice are blocked on this client.

## Requested change

Scaffold `shomei-ts-client` from Shōmei's own OpenAPI document, as Meibo and Kawa did, and publish
it the way the other Kikan clients are published. Madoguchi needs `GET /v1/auth/me` with the
caller's bearer token. Madoguchi's bridge requires an injectable `fetch`, a result that exposes the
HTTP status, and a recorded producer revision; it supplies the signal, `traceparent`,
`x-request-id` and `Authorization` header through that `fetch`.

## Acceptance

See the criteria above. Madoguchi adopts the client by building its archive from a clean checkout
and recording it in Madoguchi's `owner-clients.json`.
