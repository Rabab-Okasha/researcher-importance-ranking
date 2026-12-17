# Researcher Importance Ranking

## Overview

This project analyzes a research paper citation network to rank researchers based on the importance and influence of their work.

Using citation relationships between papers and their authors, the project applies graph algorithms to identify influential researchers.

## Dataset

The project uses two Excel files from the AMiner citation network:

- `papers.xlsx`: Contains paper IDs, authors, titles, abstracts, publication years, and venues.
- `citations.xlsx`: Contains paper IDs and their referenced papers.

The dataset covers 4,000 database research papers published between 1963 and 2010.

## Methodology

The project follows these main steps:

1. **Data Preprocessing:** Parse and clean author names and paper references.
2. **Paper Citation Graph:** Build a directed citation graph and calculate paper authority using the HITS algorithm.
3. **Author Graph:** Construct an author citation network based on citations between their papers.
4. **Personalized PageRank:** Rank authors using their initial importance derived from paper authority.
5. **Standard PageRank:** Compare rankings without personalization.
6. **Centrality Analysis:** Compare results with authority ranking, degree centrality, and eigenvector centrality.
7. **Results & Discussion:** Analyze ranking differences, bottom-ranked ties, and possible improvements.

## Technologies

- Python
- Pandas
- NetworkX
- NumPy
- Matplotlib

## Contributers
- [Malak Hassan](https://github.com/Malakhassan8)
