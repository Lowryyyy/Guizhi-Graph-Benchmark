# Guizhi Tang Heterogeneous Graph Learning - Data and Code

This repository contains the data and analysis code for a benchmarking study of
heterogeneous graph learning on a curated Traditional Chinese Medicine knowledge
graph of Guizhi Tang (Cinnamon Twig Decoction), including an external transfer
benchmark on the public Hetionet v1.0 network.

## Data

- `data/raw/` - curated inputs: Guizhi Tang compounds, compound-target
  interactions, target-disease associations, STRING protein-protein
  interactions, and curated ChEMBL drug indications.
- `data/processed/` - the assembled knowledge graph (nodes, edges, statistics)
  and the processed Hetionet subgraph used for the transfer benchmark.
- `data/docking/` - docking pairs and AutoDock Vina run settings.
- `results/` - all computed results: model comparison, baselines, permutation,
  cold start, edge ablations, bootstrap intervals, negative-sampling
  sensitivity, enrichment, docking, ligand-efficiency analysis, final
  predictions, the literature benchmark and the Hetionet benchmark.
- `figures/` - the eight figures of the study (PNG and SVG).

## Code

- `src/graph_builder.py` - assembles the knowledge graph from `data/raw/`.
- `src/train.py`, `src/model.py` - models and the leakage-free evaluation
  protocol (MLP, GCN, R-GCN, HetGNN; five seeds; validation-selected threshold).
- `src/literature_benchmark.py` - compiles and ranks the literature benchmark.
- `src/hetionet_benchmark.py` - repeats the protocol on Hetionet v1.0 (the raw
  Hetionet file is downloaded automatically, CC0).
- `src/enrichment.py`, `src/docking.py`, `src/ligand_efficiency.py`,
  `src/degree_sensitivity.py`, `src/bootstrap_ci.py` - controls and secondary
  analyses.
- `src/figures.py` - reproduces all figures.

## Requirements and usage

- Python 3.10+; install dependencies with `pip install -r requirements.txt`.
- Run `python src/graph_builder.py` and `python src/train.py` to rebuild the
  graph and the main evaluation; see `docs/DATA.md` for the data dictionary.

## License and citation

- Code and data are released under the MIT License (see LICENSE).
- Data source licences are summarised in `docs/DATA_LICENCES.md`.
- Citation: Du, Y.; Luan, F. Guizhi Tang Heterogeneous Graph Learning - Data
  and Code. Zenodo. DOI: [<to be added after publication>](https://doi.org/10.5281/zenodo.24771271).
- Contact: Feng Luan <18699001034@163.com>; Yazhou Du <2017007062@zut.edu.cn>.
