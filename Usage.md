### Table of Contents
- [CLI](#cli)
- [API](#api)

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

Here is an example:
```
cd <gram_repo>
python -m grams.cli -r \
    -i ./examples/semtab2020_novartis/tables/{filename}.json \
    -o /tmp/test/{filename}/version.01.json
```
Output of a table from the command: 

![predicted model](https://github.com/usc-isi-i2/GRAMS/raw/master/assets/sm-pred-E02EDD05.png)

The correct semantic description:

![gold model](https://github.com/usc-isi-i2/GRAMS/raw/master/assets/sm-gold-E02EDD05.png)

### API

GRAMS can also be used as a library. The starting point is the class GRAMS in the [main.py](https://github.com/usc-isi-i2/GRAMS/blob/master/grams/main.py). The class takes three parameters: `data_dir`, `cfg`, and `proxy` that we have explained above in the CLI section. To annotate a table, we only need to pass a table to the function `annotate`.

We created two Jupyter notebooks [demo](https://github.com/usc-isi-i2/GRAMS/blob/master/demo.ipynb) and [semtab-medicine](https://github.com/usc-isi-i2/GRAMS/blob/master/examples/semtab2020_novartis/main.ipynb) demonstrating how to use GRAMS's API. The former notebook shows how to fetch table from a Wikipedia page and run GRAMS to annotate the table. The later notebook shows how to load tables from disk and annotate them with the help of GRAMS.

Below is the screenshot of the second half of the [demo](https://github.com/usc-isi-i2/GRAMS/blob/master/demo.ipynb) notebook. As the notebook uses Javascript to support data curation, if we open the notebook in Github, we can't see rendered results as it is rendered as just `<IPython.core.display.Javascript object>`.

![screenshot of the demo notebook](https://raw.githubusercontent.com/usc-isi-i2/GRAMS/master/assets/demo-notebook-screenshot.png)

