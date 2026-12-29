<!-- Thompson Axiomata LLC — Brent Alexander Thompson -->
# Basic Formal Ontology (BFO) 2020: map and starter kit

![Architecture map](ontology-map.svg)

Arrows come from the ontology's own axioms, so the map shows what the files say. Source: BFO 2020, release 2024-01-29.

## Load it

[Oxigraph](https://github.com/oxigraph/oxigraph) is a small, fast graph database. Run these from the repository root.

```bash
pip install pyoxigraph
python axiomata/explore.py 21838-2/owl/bfo-core.ttl
```

`branches.rq` lists the largest class families. `relations.rq` lists the relations used most to connect classes. Edit them or write your own.

Made by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/). The ontology belongs to its authors and keeps its own license.
