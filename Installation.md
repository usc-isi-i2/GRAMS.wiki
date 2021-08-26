
### From pip

You need to have gcc in order to install `cityhash`

```bash
pip install -U sm-grams
```

### From Source (for development)

```bash
poetry install
pip install dist/*.whl
```

You can also consult the [Dockerfile](./Dockerfile) for guidance to install from scratch.

### Data for GRAMS

In order to annotate tables with concepts and relationships in Wikidata, GRAMS needs to query Wikidata to retrieve related Qnodes and Pnodes in the tables. As querying Wikidata service remotely can be slow, you can build local databases of Wikidata. The pre-built databases can be downloaded in [here](https://drive.google.com/drive/folders/1WIa8HxradZgXWfu2jhs3C4QQiH3UrCzF?usp=sharing). To build the local databases, we create a package named [kgdata](https://github.com/binh-vu/kg_data) which will process a Wikidata dump and create necessary files. Please follow the instruction in [kgdata](https://github.com/binh-vu/kg_data) repository.