# Researcher Network Analysis: Ranking & Community Detection

## Overview

This project analyzes an academic research network using graph theory and network analysis techniques, based on the AMiner citation network dataset.

The project explores two main aspects of academic research networks:

1. **Researcher Importance Ranking:** Identifying influential researchers based on citation relationships between research papers and their authors.
2. **Researcher Community Detection:** Discovering groups of researchers who collaborate closely and investigating the structure and validity of these research communities.

The project uses a collection of 4,000 database research papers published between 1963 and 2010.

---

## Repository Structure

```text
researcher-network-analysis/
│
├── data/
│   ├── papers.xlsx
│   └── citations.xlsx
│   
├── notebooks/
│   ├── 01-citation-network-analysis.ipynb
│   └── 02-researchers-community-detection.ipynb
│
├── README.md

```

---

## Dataset

The project uses two Excel files from the AMiner citation network dataset:

### 1. papers.xlsx

Contains information about 4,000 research papers.

| Column | Description |
|---|---|
| Paper_ID | Unique identifier of the paper. |
| Authors | Authors of the paper, separated by commas. |
| Title | Title of the research paper. |
| Abstract | Abstract of the paper. |
| Year | Publication year. |
| Venue | Conference or journal where the paper was published. |

### 2. citations.xlsx

Contains citation relationships between research papers.

| Column | Description |
|---|---|
| Paper_ID | Identifier of the citing paper. |
| References | IDs of the papers it cites, separated by semicolons. |

The two datasets are used to construct citation and collaboration networks for the subsequent analyses.

---

## Project Implementations

### 1: Researcher Importance Ranking

**Notebook:** `notebooks/01-citation-network-analysis.ipynb`

This implementation investigates researcher influence and importance within the academic citation network.

The analysis follows these main steps:

1. **Data Preprocessing:** Load the research papers and citation datasets and clean the relevant information.
2. **Paper Citation Network:** Construct a directed citation graph representing citation relationships between papers.
3. **Paper Authority:** Apply the HITS algorithm to calculate paper authority scores.
4. **Author Citation Network:** Construct an author-level citation network based on citations between their published papers.
5. **Personalized PageRank:** Rank researchers using personalized PageRank, incorporating paper authority as an initial importance signal.
6. **Standard PageRank:** Calculate and compare researcher rankings using standard PageRank.
7. **Centrality Analysis:** Compare the rankings with authority scores, degree centrality, and eigenvector centrality.
8. **Results & Discussion:** Examine differences between ranking methods, bottom-ranked ties, and potential improvements.

### 2: Researcher Community Detection

**Notebook:** `notebooks/02-researchers-community-detection.ipynb`

This implementation focuses on discovering research communities based on collaboration relationships between researchers.

Unlike Assignment 1, which investigates who is important in the research network, this assignment investigates **which researchers belong together**.

The implementation follows the assignment requirements through the following steps:

#### 1. Research Collaboration Network

- Parse and clean the `Authors` column into lists of researcher names.
- Construct an undirected, unweighted co-authorship graph.
- Connect two researchers if they have co-authored at least one paper.
- Analyze the network structure by reporting:
  - Number of nodes.
  - Number of edges.
  - Number of connected components.
  - Size of the largest connected component.
- Select and justify the graph portion used for the subsequent community analysis.

#### 2. Louvain Community Detection

- Apply the Louvain algorithm to identify research communities.
- Run the algorithm with at least five different random seeds.
- Investigate the stability of the detected communities across different runs.
- Select a partition for the remaining analysis.
- Calculate modularity contributions for individual communities manually and programmatically.
- Verify that the sum of the community contributions matches the overall NetworkX modularity result.

#### 3. Girvan-Newman Community Detection

- Apply the Girvan-Newman algorithm to a smaller subgraph because of its computational complexity on large networks.
- Justify the selected subgraph.
- Select and justify the appropriate partition level.
- Compare the resulting communities with those identified by Louvain on the same subgraph.

#### 4. CPM Community Detection

- Apply the Clique Percolation Method (CPM).
- Select and justify the clique size parameter `k`.
- Analyze overlapping communities.
- Report the number of researchers assigned to more than one community.

#### 5. K-Core and K-Truss Analysis

Investigate the densely connected parts of the collaboration network using:

- **K-Core:** Apply the algorithm with `k = 3`.
- **K-Truss:** Apply the algorithm with `k = 4`.

Compare the resulting subgraphs by reporting:

- Number of remaining researchers.
- Number of connected components.
- Researchers who survive in one structure but not the other.

#### 6. Citation Network and Community Relationships

- Reuse the directed, unweighted author citation graph constructed in Assignment 1, with self-citations removed.
- Use the selected Louvain partition to investigate citation relationships between communities.
- Report the number of citation edges that fall:
  - Within the same community.
  - Between different communities.

#### 7. Researcher Ranking and Community Membership

- Take the top ten researchers from the Assignment 1 ranking.
- Identify the Louvain community to which each researcher belongs.
- Identify researchers outside the analyzed graph portion.
- Explain why researchers missing from the selected graph portion do not necessarily indicate an error.

---

## Technologies & Libraries

The project is implemented in Python using the following technologies:

- **Python:** Main programming language.
- **Pandas:** Data loading and preprocessing.
- **NumPy:** Numerical computations.
- **NetworkX:** Graph construction and network analysis.
- **Matplotlib:** Network visualization and result plotting.
- **Jupyter Notebook:** Interactive implementation and experimentation.

Additional libraries may be used for specific community detection algorithms.

---

## Contributors

- [Malak Hassan](https://github.com/Malakhassan8)
 
---

## Project Context

This project explores the structure of academic research networks through graph-based analysis, combining researcher influence ranking with collaboration-based community detection.

Together, the two implementations provide different perspectives on the academic research landscape:

- **Ranking:** Who are the most influential researchers?
- **Community Detection:** Which researchers collaborate closely and form research communities?
  
## Technologies

- Python
- Pandas
- NetworkX
- NumPy
- Matplotlib
