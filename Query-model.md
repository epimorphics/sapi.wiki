The basic query model is outlined here but the calling application can preprocess requests as much as it likes in assembling query and so can extend or modify query semantics to meet particular needs.

## Query syntax

Queries are defined by a set of `parameter=[value1,...valuen]` bindings.

In GET queries these parameter bindings are specified via the query and path parameters. 

In POST queries then they are given in JSON syntax with arrays used when there are multiple bindings for a parameter.

By convention parameters starting with "_" are modifiers (sorting, views, paging) and all other parameters are filters. 

## Endpoint types

Each valid URL is mapped to either an Item or a List endpoint.

### Item endpoints

For an Item the URL defines an RDF resource to be viewed. The default view is a DESCRIBE of the resource (renderable in RDF, JSON or HTML). The endpoint specification can provide a custom DESCRIBE in order to pull in linked resources. 

The only meaningful modifier is `_view`.

For code-based configurations the calling code can simply name the query template. For file-based configurations the config file needs to specify the view as well as URL pattern to which it applies.

### List endpoints

For a list endpoint the URL indicates a logical list of resources defined by some base query. The base query may be fixed or may be a template that's instantiated by path or query parameters.

**Filters:** These take the form `p=[v1,...vn]`, which means that the set of results will be filtered to just those that have a value `vi` for the *field* `p`. Here the string `p` corresponds to the column name in a CSV result or a key in a JSON result (much like a shortname in Elda). Though it may be a key in a nested JSON object, not necessarily the root object. Elda-style chained field names `p.r.s` can be used. A filter value of `*` will match anything (so no filtering takes place).

**Custom filters:** The calling code can intercept filter style queries to apply different semantics.

**Geo filters:** Queries of the form `lat=x & long=y & dist=d` and  `easting=x & northing=y & dist=d` filter with in a geographic radius. The calling application can define which element of the resource gives the location.

**Text filters:** A parameter name can be mapped to a text query. The calling codes decides how the text search is mapped and how to perform lucene query expansion.

**Paging:** By default result lists are not paged. An endpoint can specify a soft limit (page limit if the query specifies no limit) and hard limit (absolute maximum) on the number of results, but with no such specification then queries are unbounded. A query can limit the number of results (overriding any soft limit) using `_limit=x`. It can also request results start at `y` onwards using `_offset=y` but there is no notion of a page size or page number.

**Sort:** Results can be sorted by a field using `_sort=[+-p]`. The calling application may define a default sort and may have custom sort keys that don't match field names if it so wishes.

**Views:** An list endpoing can specify different views over the same base query. The view should normally just affect which sub-tree of the resources that is send on to the client. These are indicated in the query by `_view=v` where `v` is some view name defined by the application.

**Value mapping:** The values in a filter query are mapped to typed values based on either annotations in the *ViewMap* or by syntax. If the ViewMap specifies a type for a field then the value string is mapped to that type. Otherwise a set of regular expressions are used to identify typed values (dates and date times, numbers, booleans). Turtle syntax lang-tagged literals and explicitly typed literals are allows (maybe).

## Content negotiation

All endpoints support content negotation and selection of content type by ".suffix". The suffix mapping is defined by a filter configuration in the calling application.
