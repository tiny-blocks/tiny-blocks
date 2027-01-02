# tiny-blocks catalog

Index of published tiny-blocks packages and their one-line purpose. Generated from Packagist by
scripts/refresh-catalog.py, not hand-maintained. For the full API of a package, read its README
and public PHPDoc under vendor/tiny-blocks/<name>/.

- `tiny-blocks/bsuid`: Models the WhatsApp business-scoped user ID (BSUID) as an immutable value object for PHP, with
  ISO 3166-1 country validation.
- `tiny-blocks/building-blocks`: Implements tactical DDD building blocks for PHP: entities, aggregate roots, domain
  events, snapshots, and upcasters.
- `tiny-blocks/collection`: Models a type-safe, fluent collection API for PHP with eager and lazy pipelines over arrays,
  iterators, and generators.
- `tiny-blocks/country`: Provides ISO 3166-1 country and ISO 3166-2 subdivision value objects for PHP, with Alpha-2,
  Alpha-3, numeric, and IANA timezone resolution.
- `tiny-blocks/currency`: Models ISO-4217 currencies as a PHP enum, with per-currency fraction digit resolution.
- `tiny-blocks/docker-container`: Manages Docker containers programmatically for PHP, aimed at integration tests and
  disposable infrastructure.
- `tiny-blocks/encoder`: Encodes and decodes arbitrary strings to and from Base62 for PHP.
- `tiny-blocks/environment-variable`: Provides a type-safe environment variable reader for PHP, with strict integer and
  boolean conversion.
- `tiny-blocks/http`: Typed HTTP for PHP on top of PSR-7 and PSR-18, with a fluent response builder, cookies, cache
  control, and a client with retries, redirects, and typed failures.
- `tiny-blocks/http-correlation-id`: Ensures every HTTP request has a correlation identifier propagated through
  requests, responses, and logs.
- `tiny-blocks/http-error-handler`: PSR-15 error handler that maps thrown exceptions to structured JSON error responses
  with optional logging.
- `tiny-blocks/http-health-check`: PSR-15 liveness and readiness request handlers with configurable health checks for
  HTTP services.
- `tiny-blocks/http-logging`: PSR-15 middleware that logs each HTTP request and its response, with the status, the
  duration, the query, and the body up to a limit.
- `tiny-blocks/http-query`: Typed, framework-independent toolkit for HTTP collection queries (RSQL filtering, sorting,
  and offset and cursor pagination) that never touches a data store.
- `tiny-blocks/id-number`: Immutable value objects for PHP that validate, format, and mask the identification numbers of
  people and companies, organized by issuing country.
- `tiny-blocks/ksuid`: Generates and inspects K-Sortable Unique Identifiers for PHP, globally unique and ordered by
  creation time.
- `tiny-blocks/logger`: Emits PSR-3 structured logs for PHP, with correlation tracking, a severity threshold,
  configurable redaction, and backend-neutral metrics.
- `tiny-blocks/mapper`: Maps PHP objects to and from arrays, JSON, and iterables through reflection and pluggable
  strategies.
- `tiny-blocks/math`: Arbitrary-precision numbers for PHP, where arithmetic is exact and rounding is explicit.
- `tiny-blocks/money`: Immutable money for PHP, with exact arithmetic, explicit rounding, and amounts that always fit
  the currency.
- `tiny-blocks/outbox`: Write-side adapter for the Transactional Outbox pattern that persists domain events atomically
  with aggregate state through Doctrine DBAL.
- `tiny-blocks/phone`: Provides an immutable phone number value object for PHP that reads, validates, formats, and masks
  the numbers of every country, with E.164 as the value to store.
- `tiny-blocks/time`: Models time as immutable value objects for PHP: instants, durations, periods, timezones, and
  time-of-day, all UTC-normalized.
- `tiny-blocks/uuid`: Immutable value objects for UUIDs, one type for each version, following RFC 9562.
- `tiny-blocks/value-object`: Defines the default behavior contract for PHP value objects with structural equality.
