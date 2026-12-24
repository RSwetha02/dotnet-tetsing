# ADR-0001: Bearer Authentication for the Sample API

Status: Accepted

Date: 2026-12-24

## Context

This repository currently contains no API implementation. The sample Task Management API contract needs an explicit authentication choice so that future clients and implementation work have a consistent starting point. The API is intended for authenticated callers; no public routes are part of this sample.

## Decision

Use HTTP bearer authentication with JWT-formatted access tokens for the sample API. A future implementation must validate tokens using its configured trusted issuer, audience, signature, and lifetime. All routes in the sample OpenAPI contract require bearer authentication.

## Considered Options

- Bearer access tokens: selected; supported directly by HTTP clients and OpenAPI.
- API keys: not selected; less suitable for user-scoped access.
- Public access: not selected; the sample API is defined for authenticated callers.

## Consequences

Clients must obtain and send an access token in the `Authorization: Bearer` header. A future service must be configured with trusted token-validation settings before exposing these routes. This is an accepted sample decision, not a statement that authentication or the API has been implemented.
