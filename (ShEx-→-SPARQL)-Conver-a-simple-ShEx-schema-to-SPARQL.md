# (ShEx → SPARQL) Convert a simple ShEx schema to SPARQL

It is possible to convert simple ShEx schemas to SPARQL queries.

This option can be useful when data portals contain descriptions in ShEx and one needs to create SPARQL queries from those ShEx descriptions.

Example:

```sh
rudof convert -d examples/user.shex -m shex -x sparql
```

It generates the following SPARQL query:

```sparql
prefix : <http://example.org/>
prefix xsd: <http://www.w3.org/2001/XMLSchema#>
prefix schema: <http://schema.org/>

SELECT * WHERE {
 ?this schema:name ?name .
 ?this schema:knows ?knows .
 ?this :status ?status .
}
```
