## Endpoint specifications

To define an endpoint we need:

   * URL pattern it is bound to
   * whether an item or a list endpoint
   * base query or template (if template then need parameter binding information)
   * ViewMap defining view to extract and JSON render (optional for item endpoints)
   * optional soft/hard result length limits

## Configuration files

The appbase configuration defines an area from which configuration files can be (dynamically) loaded. This can include from within the war file.

The configuration files can be JSON or YAML, for YAML then multiple "documents" in one file are supported.

A configuration document can define:

   * a named ViewMap that can be reused
   * a named query template that can be reused
   * an endpoint with either in-line or named references to query templates and ViewMap

## Programmatic 

The sapi library can be used directly from code not needing any configuration files, can configured with zero code mix and match.

For programmatic access then define a Jersey resource, capture the RequestParameters processing as much as desired, and then invoke the endpoint machinery. Can pass in ViewMap and query templates as either references to named configurations or inline data structures.
