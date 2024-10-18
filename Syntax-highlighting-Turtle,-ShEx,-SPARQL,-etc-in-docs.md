# Syntax highlighting Turtle, ShEx, SPARQL, and other custom languages

After some search, we found a way to highlight the syntax of source code snippets in custom languages which are not currently supported by default in mdbook.

The trick is more or less explained in [this issue](https://github.com/rust-lang/mdBook/issues/1870#issuecomment-1369459426) although we followed a different approach.

We didn't have to use a custom highlight.js and remained with the one that comes by default.

We added our three custom syntax highlight functions which were borrowed from the following repos:
- [turtle](https://github.com/highlightjs/highlightjs-turtle/blob/master/src/turtle.js)
- [shexc](https://github.com/highlightjs/highlightjs-shexc/blob/master/src/shexc.js)
- [sparql](https://github.com/redmer/highlightjs-sparql/blob/master/src/languages/sparql.js)

We adapted those files to register only the toplevel function and added our own version to the docs folder. 

We created a single line file [init_highlight_on_load.js](https://github.com/rudof-project/rudof/blob/master/docs/init_highlight_on_load.js) which contains this line:

```javascript
hljs.initHighlightingOnLoad();
```

And we added all those files in the book.toml section: 

```toml
additional-js = [
    "turtle.js",
    "shexc.js",
    "sparql.js",
    "init_highlight_on_load.js", # This is required as the last one after the custom highlight files to restart highlight
    ...
```

And it seems to work. 



