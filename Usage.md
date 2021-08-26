### CLI

We can invoke GRAMS from command line by calling `grams` or `python -m grams.cli`. Run `grams --help` to see the following input options.

```
Usage: cli.py [OPTIONS]

  Annotate tables using GRAMS

  Args:
      infiles: path to input tables. You can use a combination of wildcard (`*`) or named wildcard wrapped by curly brackets (e.g., `{name}` or `{group1}`), which behaves as wildcard. The named wildcard can be used in `outfiles` to name the output file. The list of input tables is retrieved by glob.glob (unix style pathname pattern expansion). Examples:
          - `/tables/{filename}.json`
          - `/tables/{filename}.csv`
      outfiles: path to the output annotations. You can only use named wildcard defined in `infiles`. Examples:
          - `/outputs/{filename}/version.01.json`
      data_dir: pass through option to GRAMS.data_dir
      proxy: pass through option to GRAMS.proxy
      cfg_file: cfg_file contains configuration of GRAMS

Options:
  -i, --infiles TEXT   path to input tables. You can use a combination of
                       wildcard (`*`) or named wildcard wrapped by curly
                       brackets (e.g., `{name}` or `{group1}`), which behaves
                       as wildcard. The named wildcard can be used in
                       `outfiles` to name the output file. The list of input
                       tables is retrieved by glob.glob (unix style pathname
                       pattern expansion). Examples: -
                       `/tables/{filename}.json` - `/tables/{filename}.csv`
                       [required]

  -o, --outfiles TEXT  path to the output annotations. You can only use named
                       wildcard defined in `infiles`. Examples: -
                       `/outputs/{filename}/version.01.json`

  -d, --data_dir TEXT  pass through option to GRAMS.data_dir
  -p, --proxy          pass through option to GRAMS.proxy
  --cfg_file TEXT      cfg_file contains configuration of GRAMS
  -r, --viz            visualize the annotated models
  --help               Show this message and exit.  
```

Besides the input tables and output directory, you can specify:
* `-d` or `--data_dir`: the directory to store Wikidata's data. You can download pre-built databases as mentioned in the installation guide to avoid sending queries to a remote Wikidata service.
* `-p` or `--proxy`: if enabled, we will send queries to the Wikidata service to retrieve entities that we do not found in the local databases.
* `--cfg_file`: location of GRAMS's configuration (you can find an example [here](https://github.com/usc-isi-i2/GRAMS/blob/master/grams.yaml))

Below is an example command:
```
python -m grams.cli -i /workspace/sm-dev/grams/examples/misc/tables/{filename}.json -o /workspace/sm-dev/grams/examples/misc/test/{filename}/version.01.json -r
```