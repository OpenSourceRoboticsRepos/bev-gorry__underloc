# CLAUDE.md

Guidance for working with this repository.

## What it is

UnderLoc (IROS 2025, arXiv 2503.04096, DOI 10.1109/IROS60139.2025.11247445): visual place recognition (VPR) on underwater surveys, then SuperPoint + LightGlue re-ranking of the top 10, homographies and segmentation masks. Python, pretrained networks only, no ROS. The images come from SQUIDLE+ through the URLs in `datasets/squidle_csv/*.csv`.

## Upstream use (pixi)

- `pixi run create_squidle_dataset`: download and resize the images (`datasets/dataset_squidle.py`)
- `pixi run pipeline`: ground truth, all VPR methods, re-ranking, evaluation
- `pixi run vpr`, `pixi run superpoint-h`: single parts; settings in `arguments/*.yaml`

## Architecture

- `underloc_utilities.py`: `create_groundtruth`, the distance matrix (database x query, metres) from latitude and longitude
- `vpr/vpr.py`: calls `Baselines/VPR-methods-evaluation/main.py` (cloned on first use) for one method; saves `<method>_similarity_matrix.npy`
- `vpr/run_all_methods.py`: rewrites the yaml file for each method and calls pixi (not used in Docker)
- `featurematching/superpoint_hierarchical.py`: matches each query with MegaLoc's top 10; saves the number of matches, the reprojection errors and the homographies
- `evaluate.py`: Recall@K and best-single-match precision-recall curves, over queries with at least one positive

## Docker

- `Dockerfile`: one Python 3.12 / PyTorch 2.5.1 (CUDA 12.1) image in place of the three pixi environments; baselines at fixed commits. Usage is in its header.
- `docker/demo.py`: stages `fetch`, `groundtruth`, `vpr <method>`, `probe`, `rerank`, `merge`, `evaluate`, `check`, `all`; runs the unmodified upstream scripts on St Helens 2011 (database) / 2013 (query), radius 3 m
- `docker/check.py`: independent numpy evaluation, comparison with Table II, result line
- Everything is written to `/data` (`DATA_DIR`): images, weights (`torch/`), matrices (`logs/`)

An NVIDIA GPU is needed (`superpoint_hierarchical.py` calls `.cuda()`); 6 GB is enough for all methods except AnyLoc (not tried).
