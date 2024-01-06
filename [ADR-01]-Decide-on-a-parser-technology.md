There seems to be several parsing technologes in Rust:
- [nom](https://docs.rs/nom/latest/nom/) which is the one used in [nemo](https://github.com/knowsys/nemo/blob/main/nemo/src/io/parser.rs). In nemo I also found a [Turtle parser in nom](https://github.com/knowsys/nemo/blob/main/nemo/src/io/parser/turtle.rs) and a [SPARQL parser in nom](https://github.com/knowsys/nemo/blob/main/nemo/src/io/parser/sparql.rs). There is another [Turtle parser](https://github.com/vandenoever/rome/tree/master/src/io/turtle) written in nom which says that passes the spec's testsuite although it seems unmaintained.
- [peg](https://docs.rs/peg/latest/peg/) which I think is used in the [SPARQL parser in oxigraph](https://github.com/oxigraph/oxigraph/blob/main/lib/spargebra/src/parser.rs). 
- [pest](https://pest.rs/) which looks nice. I didn't find SPARQL/Turtle parsers written in pest.
- [chumsky](https://docs.rs/chumsky/latest/chumsky/), seems to put emphasis on error reporting. I didn't find SPARQL or Turtle parsers in Chumsky.
- [antlr4rust](https://github.com/rrevenantt/antlr4rust) would be great to leverage my previous ANTLR parser in shex-s, but the project seems not to be active.
- [combine](https://github.com/Marwes/combine) seems to be one of the first Rust parser combinators. It defines a trait and some macros to handle cyclic recursive parsers.

I recently found the [parse-rosetta repo](https://github.com/rosetta-rs/parse-rosetta-rs) that compares different parsers in Rust. 

Given all those possibilities...I am considering using nom by now.

