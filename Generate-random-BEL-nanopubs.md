Starting with [bel.rb 0.5.0](https://github.com/OpenBEL/bel.rb/releases/tag/0.5.0) you can generate random BEL nanopubs.

First you will want to install the latest bel.rb with:

```bash
gem install bel 
```

Then you will can use the *bel generate* command to create random BEL nanopubs.

```bash
$ bel generate --help
Usage: bel [OPTIONS]... generator [OPTIONS]
Generates random BEL Nanopubs and serializes through a bel.rb translator.

Options:
  -l, --limit=<i>         The number of BEL Nanopubs to generate; default is
                          no limit. (Default: -1)
  -t, --translator=<s>    ID for bel.rb translator; defaults to "bel"
                          (default: bel)
  -s, --sample            Sample namespace values and annotations from BEL
                          resources.
  -h, --help              Show this message
```

Examples

- Generate random BEL nanopubs indefinitely.

```bash
bel generate
```

- Generate 100,000 random BEL nanopubs and translate to BNJ (BEL Nanopub JSON) format. Use `--sample` to choose actual namespace and annotation values for your nanopubs.

```bash
bel generate --limit 100000 --sample --translator json > my_nanopubs.json
```

- Generate 20000 random BEL nanopubs, without sampling, then translate to JSON Graph Format.

```bash
bel generate --limit 20000 --translator jgf > my_nanopubs.jgf
```

*Note: The `--sample` option increases the time needed for each nanopub.*