Given that rudof is split in several crates, users that want to use `rudof` can be tempted to use the different public methods provided by those _sub_-crates, which can jeopardize the dynamic evolution of the library.

There are two aspects here:

- We should try to minimize the about of things that we publish externally and may be considered a public API by external users. This point can be difficult at this moment because we are still implementing several features and most of the crates are in a flux. 
- We should create an _official_ public API and encourage users to use it. We have started to create such a public API in the [`rudof_lib`](https://docs.rs/rudof_lib/latest/rudof_lib/).

DECISION: Define a façade crate called `rudof_lib` which will implement the main functionality provided by the rudof command line interface.

The goal is that most of the functionality provided by the rudof command line tool should be available programmatically to Rust developers using only methods from the `rudof_lib` crate.

CONSEQUENCES: We expect that the methods published in `rudof_lib` will be more stable and will try to minimize the changes in its API. 
The other crates can continue evolving and may break compatibility until they are more stable.
In principle, we are allowed to add more methods to `rudof_lib` but we should think twice before removing something from it.


