The basic query model is outlined here but the calling application can process requests as much as it likes in assembling query and so can extend or modify query semantics to meet particular needs.

## Query syntax

Queries are defined by a set of `parameter=[value1,...valuen]` bindings.

In GET queries these parameter bindings are specified via the query and path parameters. 

In POST queries then they are given in JSON syntax with arrays used when there are multiple bindings for a parameter.

By convention parameters starting with "_" are modifiers (sorting, views, paging) and all other parameters are filters. 

## Endpoint types

Each valid URL is mapped to either an Item or a List endpoint.

### Item endpoints

For an Item the URL defines an RDF resource to be viewed. The default view is a DESCRIBE of the resource (renderable in RDF, JSON or HTML). The endpoint specification can provide a custom DESCRIBE in order to pull in linked resources. 

The only meaningful modifier a `_view`.

For code-based configurations the calling code can pick the query template. For file-based configurations the config file needs to specify the view as well as URL pattern to which it applies.

### List endpoints

For a list endpoint the URL indicates a logical list of resources defined by some base query. The base query may be fixed or may be a template that's instantiated by path or query parameters.

@@ Except for special cases (geo queries, custom code) then a filter in a query means that the field corresponding to `parameter` will have one of the listed values. The field name is the short name used in output formats - the CSV column name or the JSON key (though it may be a key for a nest JSON object, not necessarily the root object).

sort

view

paging


conneg

text

geo
