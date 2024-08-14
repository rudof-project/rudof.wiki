# (RDF) Show information about a Node in an RDF file

It is possible to obtain information about a node in an RDF graph.

Given the following file in `examples/user.shex`:

```turtle
prefix : <http://example.org/>
prefix xsd: <http://www.w3.org/2001/XMLSchema#>

:a :name "Alice" ;
   :birthdate "1990-05-02"^^xsd:date ;
   :enrolledIn :cs101 .

:b :name "Bob", "Robert" .

:cs101 :name "Computer Science" .   
```

If we want to obtain information about the node `:a`, we can run the following command:

```sh
rudof node -n :a examples/simple.ttl 
```

And the result will be:

```txt
Information about node
Outgoing arcs
:a
 -:enrolledIn-> 
      :cs101
 -:birthdate-> 
      "1990-05-02"^^<http://www.w3.org/2001/XMLSchema#date>
 -:name-> 
      "Alice"
```
