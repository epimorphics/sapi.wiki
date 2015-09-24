These notes are for Simple API (sapi) version 2 which is under development.

Sapi provides library and starter application for creating APIs over RDF data. It is aimed to providing customization REST-style APIs that are easy to use (focus on idiomatic JSON and CSV formats) and high performance.  Key features are:

   * Streaming throughout, can deliver large result sets.
   * Supports large queries (can POST query as well as GET resource with query parameters)
   * Support for long running queries - management of query pipeline, asynchronous queries.
   * Supports configurable HTML render, different endpoints can have different renders.
   * Flexible - can use as a component library customizing the processing at each stage, use generic implementation configured via yaml/json files or mix and match.
   * Can work with alternative stores (e.g. MongoDB).

## Design notes

   * [[Query model]] - requests, query semi-abstraction
   * [[Viewing model]]

