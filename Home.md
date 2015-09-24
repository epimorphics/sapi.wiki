# Simple API v.2

*Under development.*

Sapi provides a library and starter application for creating APIs over RDF data. It is aimed at providing customization REST-style APIs that are easy to use (focus on idiomatic JSON and CSV formats) and high performance.  Key features are:

   * Streaming throughout, can deliver large result sets.
   * Supports large queries (can POST query as well as GET resource with query parameters)
   * Support for long running queries - management of query pipeline, asynchronous queries.
   * Supports configurable HTML render, different endpoints can have different renders.
   * Flexible - can use as a component library customizing the processing at each stage, use a generic implementation configured via yaml/json files or mix and match both.
   * Can work with alternative stores (e.g. MongoDB).

This is a complete restructuring of the initial sapi design. It supports all the existing sapi use cases but is not backward compatible - both specifications and API calls need to be updated. Compared to initial sapi design it should have a clearer API structure, DRYer specifications and additional functionality (POST queries, async queries, alternative backends).

## Design notes

   * [[Query model]] - requests, query semi-abstraction
   * [[Viewing model]]
   * [[Processing pipeline]]
   * [[Configuration]]
   * [[Asynchronous queries]]

