# Libraries and tools

DCB is merely a set of ideas and concepts.
But there are already a couple of libraries and libraries that prove those in practice:

## DCB Compliant Event Stores

in alphabetical order:

### Axon Server [:octicons-link-external-16:](https://www.axoniq.io/server){:target="_blank" .small}

Commercial product with DCB support via gRPC/HTTP API by [AxonIQ](https://www.axoniq.io/){:target="_blank"}

### EventSourcing Database [:octicons-link-external-16:](https://www.thenativeweb.io/products/eventsourcingdb){:target="_blank" .small}

Commercial product with DCB support via HTTP API by [the native web](https://www.thenativeweb.io/){:target="_blank"}

### TamarackDB [:octicons-link-external-16:](https://tamarackdb.github.io/){:target="_blank" .small}

Open Source event and projection store written in Go, supporting both DCB and stream-based event sourcing via HTTP API, backed by SQLite. Maintained by [Maxime Gosselin](https://maximegosselin.com/){:target="_blank"}

### Tephra [:octicons-link-external-16:](https://tephra.tqwewe.com/){:target="_blank" .small}

Open Source Event Store written in Rust with DCB support via a custom Protobuf-over-TCP protocol by [Ari Seyhun](https://github.com/tqwewe){:target="_blank"}

### UmaDB [:octicons-link-external-16:](https://umadb.io/){:target="_blank" .small}

Open Source Event Store specifically written to support DCB via gRPC API by John Bywater

## SDKs, Frameworks, Clients and Tools

#### C\#

- `Opossum`[:octicons-link-external-16:](https://github.com/majormartintibor/Opossum){:target="_blank" .small} (file system based Event Store that implements the DCB specification, [`Opossum Nuget Package`](https://www.nuget.org/packages/Opossum/))
- `Sekiban.Dcb`[:octicons-link-external-16:](https://github.com/J-Tech-Japan/Sekiban?tab=readme-ov-file#dcb-dynamic-consistency-boundary){:target="_blank" .small} (active dev, PostgreSQL support, [`Sekiban.Dcb Nuget Package`](https://www.nuget.org/packages/Sekiban.Dcb), using Orleans Actor Model)

#### Elixir

- `Fact`[:octicons-link-external-16:](https://github.com/evntd/fact){:target="_blank" .small} (active dev, Elixir library that provides a file system based event store database)

#### Gleam

- `factos`[:octicons-link-external-16:](https://tangled.org/renatillas.dev/factos){:target="_blank" .small} (DCB-Compliant monorepo of libraries. Factos being the eventstore agnostic, and factos_pog, factos_cf, and factos_sqlight being the eventstores for postgres, clouflare workers, and sqlite respectively. The monorepo also contains an examples folder with the dcb webpage examples translated to gleam + factos) 

#### Go

- `collie`[:octicons-link-external-16:](https://github.com/DenBeke/collie){:target="_blank" .small} (active dev, DCB-Compliant event sourcing library in Go, using Postgres directly as its event store, with an in-memory store for tests, projections, a command framework with conflict retries, and optional per-subject encryption for crypto-shredding. See the [introduction blog post](https://denbeke.be/blog/programming/introducing-collie-nine-months-of-dcb-event-sourcing-in-go-postgres-rounded-up-into-a-library/))
- `fairway`[:octicons-link-external-16:](https://github.com/err0r500/fairway){:target="_blank" .small} (DCB-Compliant EventSourcing framework built on top of FoundationDB, demo application available)
- `go-crablet`[:octicons-link-external-16:](https://github.com/rodolfodpk/go-crablet){:target="_blank" .small}

#### Java

- Axon Framework [:octicons-link-external-16:](https://www.axoniq.io/framework){:target="_blank" .small} Event Sourcing Framework with support for DCB since version 5
- Occurrent [:octicons-link-external-16:](https://occurrent.org/documentation#dynamic-consistency-boundary){:target="_blank" .small} Event Sourcing library for the JVM based on CloudEvents, composed from small framework-agnostic modules with optional Spring Boot starters, where DCB and stream-based event sourcing share the same Event Store and the domain model does not have to depend on Occurrent
- `@sliceworkz/eventstore`[:octicons-link-external-16:](https://github.com/sliceworkz/eventstore){:target="_blank" .small} DCB-Compliant Eventstore in Java/Postgres (Open Source - LGPL)


#### JavaScript/TypeScript

- `@dcb-es/event-store`[:octicons-link-external-16:](https://github.com/kraken-tech/dcb-event-store){:target="_blank" .small} (work in progress)
- `boundlessdb`[:octicons-link-external-16:](https://boundlessdb.dev){:target="_blank" .small} A DCB-inspired Event Store for TypeScript, with SQLite, PostgreSQL, browser and in-memory storage
- `ts-effect-crablet`[:octicons-link-external-16:](https://github.com/rodolfodpk/ts-effect-crablet){:target="_blank" .small} (experimental, pre-release; a TypeScript framework on Effect and PostgreSQL that tries to follow the DCB specification, with the [dcb.events examples](https://github.com/rodolfodpk/ts-effect-crablet/blob/main/docs/concepts/dcb-examples.md) written in it and tested on PostgreSQL)

#### Kotlin

- `FactStore` [:octicons-link-external-16:](https://github.com/fact-store/factstore){:target="_blank" .small} (work in progress)
- Occurrent [:octicons-link-external-16:](https://occurrent.org/documentation#dcb-query-dsl){:target="_blank" .small} Kotlin DSLs for DCB deciders and criteria on the library listed under Java, with the [dcb.events example patterns](https://github.com/johanhaleby/occurrent/tree/main/example/domain/dcb-patterns) implemented in Kotlin

#### PHP

- `wwwision/dcb-eventstore`[:octicons-link-external-16:](https://github.com/bwaidelich/dcb-eventstore){:target="_blank" .small} (work in progress)
- `gember/event-sourcing`[:octicons-link-external-16:](https://github.com/GemberPHP/event-sourcing){:target="_blank" .small} (work in progress)
- `backslashphp/backslash`[:octicons-link-external-16:](https://github.com/backslashphp/backslash){:target="_blank" .small} (fully documented, demo application available)

#### Python

- Event Sourcing in Python[:octicons-link-external-16:](https://eventsourcing.readthedocs.io/en/stable/topics/dcb.html){:target="_blank" .small} (Production/Stable)

#### Ruby

- `ortegacmanuel/kroniko`[:octicons-link-external-16:](https://github.com/ortegacmanuel/kroniko){:target="_blank" .small} (work in progress)

#### Rust

- Disintegrate `disintegrate-es/disintegrate`[:octicons-link-external-16:](https://disintegrate-es.github.io/disintegrate/){:target="_blank" .small} (slightly different approach, inspired by the original ideas of DCB)
- Happenstance `Wet-Ink-Corporation/happenstance`[:octicons-link-external-16:](https://github.com/Wet-Ink-Corporation/happenstance/){:target="_blank" .small} (An opinionated, storage-agnostic event sourcing library for Rust, built on the Dynamic Consistency Boundary specification: a contract for storage, and a published conformance suite that decides who meets it.)
- `skilj`[:octicons-link-external-16:](https://codeberg.org/gklijs/SklilJ){:target="_blank" .small} (Open Source, Postgres-backed library for event-sourced DDD applications with a GraphQL and REST surface, [crates.io](https://crates.io/crates/skilj))

#### Scala

- `dcb-store-scala` [:octicons-link-external-16:](https://github.com/carsten-langer/dcb-store-scala){:target="_blank" .small} Small Scala 3 API for DCB event stores, incl. conformance specification, an example in-memory implementation, and showcasing usage based on the [dcb.events examples](https://dcb.events/examples/).
- `dcb-store-sw-eventstore` [:octicons-link-external-16:](https://github.com/carsten-langer/dcb-store-sw-eventstore){:target="_blank" .small} Small Scala 3 adapter that implements the generic API of `dcb-store-scala` on top of third party
`sliceworkz-eventstore` (see Java frameworks on this page).

#### Agent skills

- `dcb-notation`[:octicons-link-external-16:](https://github.com/dcb-events/dcb-playground/tree/main/skills/dcb-notation){:target="_blank" .small} (experimental, writes and changes models in the [DCB notation](../notation/index.md), converts existing Event Sourcing apps to them or redesigns them to be simpler)

## Add your own

If you are working on a library related to DCB or on a compatible (see [specification](../specification.md)) Event Store, feel free to open a Pull request in the Github Repository[:octicons-link-external-16:](https://github.com/dcb-events/dcb-events.github.io/edit/main/docs/resources/libraries.md){:target="_blank" .small} of this website to add it to the list above
