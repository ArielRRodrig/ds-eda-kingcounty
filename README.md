# Waterfront on a Budget: Finding a Home in King County

Exploratory data analysis of about 21,600 home sales in King County, Washington (Seattle area), from May 2014 to May 2015. The goal: find the best waterfront homes for a fictional buyer, Larry Sanders, who wants a **waterfront home** that is **affordable**, **isolated** and still **central**.

## Approach

- Loaded the data from a PostgreSQL database with SQL and explored it with pandas and fg-data-profiling.
- Compared waterfront and inland prices, and mapped waterfront prices with GeoPandas and contextily.
- Engineered a **centrality** feature: the shortest **drive distance** to downtown Seattle or Bellevue, calculated on the OpenStreetMap road network with OSMnx and NetworkX. Straight-line distances are misleading here because of the many lakes and inlets.
- Used PCA and a correlation matrix to understand how house features relate.
- Filtered central waterfront homes for above-median isolation and below-median price per square foot.

## Key results

- Waterfront homes cost about **3.4× more** than inland homes (median \$1.51M vs. \$450k).
- There is a clear **trade-off between centrality and price**. Isolation, however, is only weakly related to price.
- The three best offers cost **\$380k, \$540k and \$960k**, far below the waterfront median.

## Repository contents

| File / folder | Description |
|---|---|
| [`eda_project_RODRIGUEZ_OK.ipynb`](eda_project_RODRIGUEZ_OK.ipynb) | Full analysis, from data loading to recommendations |
| [`column_names.md`](column_names.md) | Data dictionary |
| `images/` | Figures used in the notebook |
| `data/` | Local data folder (not tracked in git) |

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```bash
git clone git@github.com:ArielRRodrig/ds-eda-kingcounty.git
cd ds-eda-kingcounty
uv sync
```

The raw data is not included. To fetch it from the database, copy `.env.example` to `.env` and add your credentials. Alternatively, download the [King County dataset from Kaggle](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction) and save it as `data/King-County_data.csv`. The road network is downloaded from OpenStreetMap on the first run (this takes several minutes) and then cached in `data/`.

## Data sources

- House sales: King County House Sales dataset
- Road network: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, via OSMnx
- Basemaps: Esri World Topo Map, via contextily


---


### Instructions

### 1. Clone the Repository

Copy the SSH URL from the **Code** button on GitHub, then run:

```bash
git clone <copied-ssh-url>
```

The copied SSH URL will look like `git@github.com:<your-username>/<repo-name>.git`.

---

### 2. Move into the Project Folder and Install Dependencies

This installs all dependencies and creates a virtual environment in `.venv/`.

```bash
cd <repo-name>
uv sync
```

> [!TIP]
> Need a library that is not installed yet (for example a mapping)? Add it with `uv add <package-name>`. This updates `pyproject.toml` and `uv.lock` and installs it into your `.venv`. Commit both files; teammates then run uv sync after pulling to get the same environment.

---

### 3. Set up your Database Credentials

The data-fetching notebook reads the database connection details from a `.env` file. Copy the template and fill in your own values:

```bash
cp .env.example .env
```

Open `.env` and replace the placeholders with the credentials for the King County housing database (the same ones you use in DBeaver). These values feed [**03 - Fetching the Data**](03_fetching_the_data_eda.ipynb).

> [!CAUTION]
> `.env` holds secrets and must never be committed. It is already listed in `.gitignore`. Only `.env.example`, with placeholder values, belongs in the repository.

---

### 4. Open the Notebooks

> [!NOTE]
> Make sure you open VS Code from the project root so it automatically detects the environment created by uv sync.

Launch VS Code in the project root folder:

```bash
code .
```

Then open a notebook and select the Python environment created by `uv sync` as the kernel.

## References & Further Reading

- [**House Sales in King County dataset**](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction): The source dataset, with column descriptions and community notebooks.
- [**Pandas user guide**](https://pandas.pydata.org/docs/user_guide/index.html): The official guide to data manipulation with pandas.
- [**Seaborn tutorial**](https://seaborn.pydata.org/tutorial.html): Statistical data visualization in Python.
- [**SQLAlchemy documentation**](https://docs.sqlalchemy.org/en/20/): The database toolkit used to query PostgreSQL from Python.
- [**Hypothesis generation for EDA**](https://www.analyticsvidhya.com/blog/2020/11/an-efficient-way-of-performing-eda-hypothesis-generation/): How to form research questions and hypotheses before diving into the data.
- [**EDA Checklist**](https://github.com/neuefische/datascience-infographics/blob/main/EDA_Checklist.md): A phase-by-phase checklist for working through an exploratory analysis.
- [**Detailed EDA with Python**](https://www.kaggle.com/code/ekami66/detailed-exploratory-data-analysis-with-python): A worked example of a thorough EDA notebook on real data.
- [**Tips for data science presentations**](https://www.dataknowsall.com/storytelling.html): Storytelling techniques for presenting results to a non-technical audience.
