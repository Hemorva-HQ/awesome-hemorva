# Awesome Hemorva

A curated list of Hemorva resources: the framework, its website, skills,
examples, and the Blood packages it builds on. Hemorva `0.1.1` is the first
release meant for public use. It is still pre-1.0, and Blood's crypto and
TLS remain unaudited.

## Hemorva

- [hemorva](https://github.com/Hemorva-HQ/hemorva) — the framework: workspace, core package, examples, and the `hemorva-create` scaffold wrapper.
- [website](https://github.com/Hemorva-HQ/website) — documentation site, deployed at https://hemorva.pages.dev.
- [skills](https://github.com/Hemorva-HQ/skills) — agent skill for Hemorva patterns, middleware, and consumption.

## Consume it

From an empty Blood project:

```sh
blood pkg add github:Hemorva-HQ/hemorva@v0.1.1
```

Copy the grants that `pkg add` prints into your `package.blood`. There is
no central registry; tags pin versions.

## Examples in the framework repo

- `examples/hello-world` — derived service, layer, and `DocsApp`, no database.
- `examples/rest-api` — product CRUD on SQLite with a versioned migration.
- `examples/authentication` — register/login/me with Argon2id and JWT.
- `examples/middleware` — CORS, request ID, and logging wrappers together.

## Blood packages Hemorva builds on

- [`http`](https://github.com/anomalyco/blood/tree/dev/pkg/http) — HTTP/1.1 and HTTP/2, routing, OpenAPI, CORS helpers, graceful serve.
- [`sql`](https://github.com/anomalyco/blood/tree/dev/pkg/sql) — database interface, row decoding, migrations.
- [`sql.sqlite`](https://github.com/anomalyco/blood/tree/dev/pkg/sql/sqlite) — SQLite adapter over `bsqlite`.
- [`jwt`](https://github.com/anomalyco/blood/tree/dev/pkg/jwt) and [`crypto`](https://github.com/anomalyco/blood/tree/dev/pkg/crypto) — tokens and Argon2id (unaudited pre-alpha).
- [`log`](https://github.com/anomalyco/blood/tree/dev/pkg/log) — sinks for `std.Log`.

## Contributing

Additions go in the matching section with a one-line description of what
it is and why it belongs. Links must resolve; examples must still run
against the tagged frame release.