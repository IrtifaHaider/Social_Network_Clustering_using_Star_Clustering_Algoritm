# Star-Based Community Detection in Social Networks: Beyond the Hub Effect with Star+

Star+ is a modified version of the Star clustering algorithm (Aslam, Pelekhov, Rus). It keeps the Star cover as phase 1 and adds a refinement phase that fixes the fragmented clusters Star produces on social networks. It is deterministic and uses no random numbers.

## The idea in four lines

1. **Star cover.** Pick the node with the most neighbours as a hub. The hub and its uncovered neighbours form a cluster. Repeat. Ties go to the node with more neighbours, then to the smaller id.
2. **Local moving.** Move each node to the neighbouring cluster that raises modularity Q the most.
3. **Merging.** Merge two clusters when that raises Q.
4. Repeat steps 2 and 3 until nothing changes (cap: 20 rounds, 50 sweeps per round; never reached in our runs).

## Files in this repository

```
.
├── README.md
├── Star_plus_SUPERVISOR_v5.ipynb      # the notebook: run this
├── results/
│   ├── results_three_datasets.csv     # F1, NMI, ARI, Q, time, groups found (all methods, all datasets)
│   ├── summary_ground_truth.csv       # the short table for the supervisor
│   ├── complexity_measured.csv        # measured running time per method and dataset
│   └── results_star_plus.zip          # all of the above and the figures in one file
└── figures/
    ├── fig_F1_three_datasets.png      # pairwise F1 bar chart
    ├── fig_NMI_ARI_Q.png              # NMI, ARI and Q bar charts
    ├── fig_clusters_Karate_Club.png   # ground truth against the four methods
    ├── fig_clusters_Football.png
    ├── fig_clusters_Polbooks.png
    ├── fig_scaling.png                # runtime growth on LFR graphs
    └── fig_tradeoff.png               # F1 against time
```

The notebook writes the CSV and PNG files next to itself in Colab. Move them into `results/` and `figures/` when you upload. The last cell makes `results_star_plus.zip` for you.

The report is a separate Claude Doc and the paper is a separate Overleaf project, so neither lives in this repository.

## How to run

1. Open `Star_plus_SUPERVISOR_v5.ipynb` in Google Colab (Runtime, Run all).
2. It needs `networkx`, `numpy`, `pandas`, `scikit-learn`, `scipy` and `matplotlib`, which Colab already has.
3. It downloads the three datasets from Mark Newman's network data page into a `data/` folder, so it needs internet. If the download fails, Colab asks you to upload the `.zip` or `.gml` file, which you can get from the same page.
4. The last cell downloads `results_star_plus.zip` with every table and figure.

## Datasets

| Network | Nodes | Edges | True groups |
| --- | --- | --- | --- |
| Karate Club | 34 | 78 | 2 |
| Football | 115 | 613 | 12 |
| Polbooks | 105 | 441 | 3 |

Polbooks: the network is by V. Krebs, and the labels (liberal, neutral, conservative) were assigned by M. E. J. Newman from Amazon descriptions and reviews.

## Methods compared

- **Star**: the original algorithm.
- **Star+**: this work.
- **K-Means\***: scikit-learn K-Means on adjacency rows, k-means++ start, 10 restarts.
- **K-Medoids\***: alternating K-Medoids on shortest-path distances, 10 restarts.

The asterisk means the method was told the true number of groups k. Star and Star+ were not. K-Means\* and K-Medoids\* are averaged over 20 runs. Star and Star+ are single deterministic runs.

## Metrics

Pairwise F1 (main), NMI, ARI, modularity Q, and the number of groups found against the true number.

## Results (pairwise F1 / NMI / time in ms / groups found)

| Network | Star | Star+ | K-Means\* | K-Medoids\* |
| --- | --- | --- | --- | --- |
| Karate Club | .742 / .545 / 1.82 / 4 | .754 / .581 / 2.44 / 3 | .939 / .837 / 13.04 / 2 | .832 / .649 / 5.38 / 2 |
| Football | .504 / .698 / 4.77 / 18 | .824 / .890 / 10.60 / 10 | .877 / .914 / 47.23 / 12 | .482 / .652 / 21.61 / 12 |
| Polbooks | .422 / .396 / 2.12 / 21 | .775 / .560 / 3.89 / 5 | .525 / .352 / 15.14 / 3 | .716 / .485 / 13.91 / 3 |

Times come from one Colab session, so treat them as indicative.

## Complexity

- Star: O(n log n + m).
- Star+: O(n log n + (S + T log n)·m), where S is the number of sweeps and T the number of rounds. We measured at most 4 rounds and 29 sweeps on 40 LFR graphs with n = 1000.
- K-Means\*: O(R·t·k·n²) time and O(n²) memory. K-Medoids\*: O(n(n+m)) + O(R·t·n²) time and O(n²) memory.
- Measured runtime slopes on LFR graphs (μ = 0.3, n = 500 to 3000): Star 1.30, Star+ 1.41, K-Means\* 2.81, K-Medoids\* 2.25. Only four points on one machine, and the Star line is noisy.

## Honest limitations

- Star+ is not state of the art. It matches Louvain and Leiden, and Infomap is better on large clean networks.
- Ground truth is one view of a network, not the only valid one.
- Star and Star+ are single runs, so there is no spread to report for them.

## Citing

The report cites the original Star papers (Aslam et al. 2004, 1998, 2000, 2006) and 35 other works. 

## AI assistance

Parts of the code and report were written with help from an AI assistant (Claude). 
