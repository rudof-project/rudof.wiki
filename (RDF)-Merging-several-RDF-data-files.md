# (RDF) Merging several RDF data files

The `data` option can be used to parse one or more RDF data files, merge them and serialize them to any of the RDF formats supported. 

As an example:

```sh
rudof data example/user.ttl example/simple.ttl
```

will parse both RDF data files, merge them and serialize them using the default format (Turtle). 

It is possible to serialize the files using a different format, like `ntriples`, `rdfxml`, etc. 

For example, the following command will output the result in RDF/XML:

```sh
rudof data example/user.ttl example/simple.ttl -r rdfxml
```