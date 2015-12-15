# Query transforms

To deal with allowing different implementations of
GeoQuery (and Text) searches, lib's QueryShape can
be configured to run query transforms to generate 
the appropriate graph patterns from the abstract spec.

To configure these transforms from an app.conf
takes two pieces of configuration.

First ensure the GeoQuery class is loaded to make
the geoquery transforms available:

    usesGeoQuery          = com.epimorphics.sparql.geo.LoadGeoQuery

`usesGeoQuery` is not referred to elsewhere; this just forces
LoadGeoQuery to load, which further loads GeoQuery. (GeoQuery
does not have or need a no-argument constructor and so is
not a suitable Component.)

Then

    apptransforms = com.epimorphics.simpleAPI.queryTransforms.AppTransforms
    apptransforms.include = GeoQuery:ByJenaText

creates the `apptransforms` component and initialises it with the
GeoQuery transform that targets the JenxText implementation.
The name `apptransforms` is fixed (to allow the `SparqlEndpointSpec`
to find the transform names from the transform component.)

This sets the default GeoQuery transform for all components of this app.
To change the transform for a particular app, add a `transform`
property to the endpoint spec with the transform name as its value.

# geoqueries

To configure a geoquery in an endpoint spec, rather than using the
`query` member use geoquery eg:

    geoquery : 
        var : "id"
        name : "withinCircle"
        values : [60.1, 19.2, 11.0]

Change the name and values as appropriate for the query. The default
for `var` is `id`.








