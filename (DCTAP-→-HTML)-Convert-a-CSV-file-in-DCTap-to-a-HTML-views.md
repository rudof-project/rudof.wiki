# (DCTAP → HTML) Convert a CSV file in DCTAP to HTML

Convert DCTAP files in CSV to HTML pages

```sh
mkdir target/book
rudof convert -m dctap -x html -s examples/simple.csv -f csv -t target/book
```

It generates an HTML view of the shapes contained in the DCTap file.
