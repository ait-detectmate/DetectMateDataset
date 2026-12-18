# DetectMate Dataset

Downloads and processes log datasets for use with `DetectMate`. Datasets are downloaded and processed only once, then cached locally for future use without requiring additional downloads.

## Install the dependency

From this repository's root directory, install into the active virtual environment:

```bash
uv pip install .
```

To install into another project's virtual environment, run this from that project
and provide the path to this repository:

```bash
uv pip install /path/to/DetectMateDataset
```

## Usage

### Command line

To use the command line use:

```bash
uv run logdataset -h
```

### Download / load dataset

To download dataset for the first time do like the example.

```bash
uv run logdataset load_dataset AIT_v2_harrison Intranet-Apache
```

Alternative you can load the dataset from a python code:

```python
from logdatasets import api

db = api.load_dataset("AIT_v2_harrison", "Intranet-Apache", do_cache=True)
```


## Developers

Install dependencies and commit hook.

```bash
uv sync --dev
uv run prek install
```

## Cross-repo checks

Pull requests here run the Ecosystem check from [DetectMateWorkspace](https://github.com/ait-detectmate/DetectMateWorkspace): it runs the workspace's `fast` suite, which tests Dataset together with the other DetectMate repos. If a change needs a matching PR in another DetectMate repo, pair them with a line in the PR body, for example `Depends-On: ait-detectmate/DetectMatePerformance#123`. Every push to `development` starts the DetectMateWorkspace lock advance, which records the combination of repo commits that passes together.
