
### From pip

Note: for this method, your python version must be *at least 3.8*

```bash
pip install -U sm-grams
```

If you encounter errors related to compilation. It's likely that you need to have `gcc` in order for pip to compile a dependency package `cityhash`.

### From Source (for development)

We use [poetry](https://python-poetry.org/) to manage dependencies (`pip install poetry`)

```bash
poetry install
poetry build
pip install dist/*.whl
```

### Docker container

Checkout [Dockerfile](https://github.com/usc-isi-i2/GRAMS/blob/master/Dockerfile).

### Data for GRAMS

In order to annotate tables with concepts and relationships in Wikidata, GRAMS needs to query Wikidata to retrieve related Qnodes and Pnodes in the tables. As querying Wikidata service remotely can be slow, you can build local databases of Wikidata. The pre-built databases can be downloaded [here](https://drive.google.com/drive/folders/1WIa8HxradZgXWfu2jhs3C4QQiH3UrCzF?usp=sharing). To build the local databases, we create a package named [kgdata](https://github.com/binh-vu/kg_data) which will process a Wikidata dump and create necessary files. Please follow the instruction in [kgdata](https://github.com/binh-vu/kg_data) repository.