# SPADE-Dependency-Archive

Archive of dependencies used by [SPADE](https://github.com/ashish-gehani/spade), a provenance system.

SPADE's build system fetches third-party libraries at build time. This repository preserves those libraries so that SPADE can be built without relying on their original upstream sources remaining available.

## lib/

The `lib/` directory mirrors the contents of SPADE's own `lib/` directory — the JAR files that SPADE ships with and links against at compile and runtime. These include libraries for graph processing, RDF/SPARQL, serialization, database connectors, networking, and SPADE's own prebuilt artifacts.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
