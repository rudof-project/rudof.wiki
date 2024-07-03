# (DCTap → ShEx) Convert a CSV file in DCTap to a ShEx schema

It is possible to convert a DCTap file in CSV to ShEx. 

For example, the `user.csv` file in [`examples/user.csv`](https://github.com/weso/shapes-rs/blob/master/examples/user.csv) can be converted to a ShEx schema running:

```sh
rdfsx convert -m dctap -s examples/user.csv -f csv -x shex
```



