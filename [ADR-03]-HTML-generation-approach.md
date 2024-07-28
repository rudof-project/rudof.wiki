# [ADR 03] HTML generation approach

## Context 

We want to generate HTML views of simple ShEx/SHACL schemas which look similar to [Schema.org](https://schema.org/) where, for example, a Person is represented as a table with all the properties, expected types for its values and a description. 

We already have some running prototype in [shapes converter](https://github.com/weso/shapes-rs/tree/master/shapes_converter/src/shex_to_html) but we generate HTML in an ad-hoc way and we think it would make more sense to use an external, well maintained library. 

## Alternatives considered
- Continue with our own approach. At this moment we are using a set of simple functions written by us to generate HTML. The advantage is 0 external dependencies and 100% fit for our use case. The disadvantage is more code to maintain and that it may be better to leverage on a lot of high quality code that has already been written. 
- [Build_html](https://docs.rs/build_html/2.5.0/build_html/) is a crate that allows to build HTML code programmatically. It seems to be _the_ library that does what we implemented but has its own crate with well documentation and so on. I am not sure if there is a lot of users that follow this approach, but at least there are [some crates that depend on it](https://crates.io/crates/build_html/reverse_dependencies).
- [html](https://crates.io/crates/html) seems a similar crate but with more emphasis on well typed HTML. In principle it also looks promising but it seems to be a side project of a single author [without a lot of dependant crates](https://crates.io/crates/html/reverse_dependencies).
- [askama](https://crates.io/crates/askama) is a template-like system for Rust. It may make more sense to define a set of templates a fill those templates with the different values. 
- [minininja](https://docs.rs/minijinja/latest/minijinja/index.html) is another template engine similar to askama and compatible with [jinja2](https://jinja.palletsprojects.com/). It seems quite powerful and I think it can suppport reading the templates from a folder which in askama seems more difficult. 
- [quick-xml](https://crates.io/crates/quick-xml) is an XML reader and writer. It seems it is [used a lot](https://crates.io/crates/quick-xml/reverse_dependencies) and if it can write XML it can also write HTML. However, it may be too low level for what we want.
- [Other web frameworks in RUST](https://github.com/flosse/rust-web-framework-comparison). There are several Rust based web frameworks and some of them have template systems to generate HTML. For example, [yew](https://yew.rs/) has an [`html!` macro](https://yew.rs/docs/concepts/html) that can be used to generate HTML, but yew is considered as outdated in [that comparison](https://github.com/flosse/rust-web-framework-comparison). We may need to do more research on that list to check if someone fits our use case.


## Decision 

We opted for [minininja](https://docs.rs/minijinja/latest/minijinja/index.html) because it seems to allow dynamic template loading so a user can change the default templates and the [templates](https://github.com/weso/shapes-rs/tree/master/shapes_converter/default_templates) can be familiar for people using [jinja2](https://jinja.palletsprojects.com/) templates.



