We will make use of the [UserShape example in SHACL](https://book.validatingrdf.com/bookHtml011.html#ch050SHACLExample) from the [Validating RDF Data](https://book.validatingrdf.com/) book to demonstrate tha capabilities of the SHACL validator we propose.

```sh
cargo run -- shacl-validate --shapes examples/book.ttl --data examples/book_conformant.ttl
```

```sh
cargo run -- shacl-validate --shapes examples/book.ttl --data examples/book_non-conformant.ttl
```