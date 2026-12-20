# Star+: Refining Star Clustering for Parameter-Free Community Detection in Social Networks

Star+ builds on the Star clustering algorithm of Aslam, Pelekhov and Rus. It keeps the Star cover as its first phase. A second phase then repairs the small, broken-up clusters that Star leaves on social networks. Star+ needs no preset number of groups *k*, and because it uses no random numbers, it gives the same result every time.

The study has two stages:

1. **Stage 1.** The original Star algorithm runs as a baseline against *k-means* and *k-medoids*. Here we find its weakness: Star splits real communities into too many groups, which lowers modularity.
2. **Stage 2.** Star+ repairs those groups, and we compare it again with Star, *k-means* and *k-medoids*.

## How Star+ works

1. **Star cover.** Take the free node with the highest strength (number of neighbours) as a hub. The hub and its free neighbours form a cluster. Repeat until every node has a cluster. Ties go to the node with more neighbours, then to the smaller id.
2. **Local moving.** Visit the nodes from strongest to weakest. Move each one to the neighbouring cluster that raises modularity *Q* the most, if any does. Repeat until a full sweep moves no node.
3. **Merging.** Join the pair of neighbouring clusters with the largest positive gain in *Q*, and keep going until no join helps. A lazy max-heap tracks the best pair.
4. **Repeat** steps 2 and 3 until nothing changes.

The code has a safety cap of 20 rounds and 50 sweeps per round. On our three datasets the cap was never reached: Star+ stopped after 2 to 3 rounds and 5 to 6 sweeps, with 10 to 38 node moves and at most 4 merges.

## Files in this repository

```
.
├── README.md
├── Star_plus.ipynb          # the notebook: run this
├── results/
│   ├── results_three_datasets.csv   # k found, Q, NMI, ARI, F1, time (all methods, all datasets)
│   ├── summary_ground_truth.csv     # groups found and nodes in the right group
│   ├── complexity_measured.csv      # time per run, Star+ rounds/sweeps, k-means/k-medoids iterations
│   └── scaling_seconds.csv          # run time on LFR graphs, n = 500 to 3000
└── figures/                         # every figure as .pdf (vector) and .png (600 dpi)
    ├── fig_F1_three_datasets        # pairwise F1 bar chart
    ├── fig_NMI_ARI_Q                # NMI, ARI and Q bar charts
    ├── fig_stage1_sizes             # Stage 1: groups found by Star against the true groups
    ├── fig_clusters_all             # ground truth and the four methods on all three networks
    ├── fig_clusters_<dataset>       # the same, one network per file
    ├── fig_scaling                  # run time against network size (LFR graphs)
    └── fig_tradeoff                 # F1 against run time
```

## How to run

1. Open `Star_plus.ipynb` in Google Colab and choose **Runtime → Run all**.
2. It needs networkx, numpy, pandas, scikit-learn, scipy and matplotlib. Colab already has them all.
3. Karate Club comes from NetworkX. Football and Political books are downloaded from Mark Newman's network data page into a `data/` folder, so the notebook needs internet. If the download fails, Colab asks you to upload the `.zip` or `.gml` file, which you can get from the same page.
4. The last cell saves every table and figure into `star_plus_results.zip` and downloads it.

## Datasets

| Network | Nodes | Edges | True groups | Ground truth |
|---|---|---|---|---|
| Karate Club | 34 | 78 | 2 | the two factions after the club split |
| Football | 115 | 613 | 12 | conferences |
| Political books | 105 | 441 | 3 | liberal, neutral, conservative |

The political books network was compiled by V. Krebs. M. E. J. Newman assigned the labels.

## Methods compared

| Method | Input | Told the true *k*? | Random? | Runs |
|---|---|---|---|---|
| Star | graph | no | no | 1 |
| Star+ (this work) | graph | no | no | 1 |
| *k-means* | rows of the adjacency matrix (scikit-learn, k-means++ start, 10 restarts) | yes | yes | 20, mean ± std |
| *k-medoids* | shortest-path lengths (alternating updates, 10 restarts, at most 100 iterations) | yes | yes | 20, mean ± std |

*k-means* and *k-medoids* were given the true number of groups. Star and Star+ were not, so they solve a harder problem. On a new network *k* is unknown, and the two baselines would first need a method that picks *k*, such as the silhouette or the gap statistic.

## Scores

- **Pairwise F1 (main score):** compares every pair of nodes with the ground truth. It is fair for any number of found groups.
- **NMI** and **ARI:** standard agreement scores with the ground truth.
- **Modularity *Q*:** how tightly knit the groups are. It needs no ground truth.
- **Groups found** and **nodes in the right group:** the second uses a one-to-one pairing of found and true groups.

## Results

Pairwise F1 / modularity *Q* / groups found:

| Network (true *k*) | Star | Star+ | *k-means* | *k-medoids* |
|---|---|---|---|---|
| Karate Club (2) | 0.742 / 0.287 / 4 | **0.754** / **0.395** / 3 | 0.939 / 0.371 / 2 | 0.832 / 0.297 / 2 |
| Football (12) | 0.504 / 0.361 / 18 | **0.824** / **0.605** / 10 | 0.877 / 0.587 / 12 | 0.482 / 0.363 / 12 |
| Political books (3) | 0.422 / 0.360 / 21 | **0.775** / **0.527** / 5 | 0.525 / 0.355 / 3 | 0.716 / 0.446 / 3 |

Bold: best F1 of the two methods not told *k*, and best *Q* of all four methods.

- **Stage 1:** Star returns far too many groups (4 for 2, 18 for 12, 21 for 3), and its modularity is the lowest or close to the lowest on every network.
- **Star+ against Star:** Star+ raises the pairwise F1 on all three networks and brings the number of groups much closer to the truth.
- **Star+ against *k-means* and *k-medoids*:**
  - Star+ has the highest modularity on every network.
  - On political books it beats both baselines on every score, although they were told *k*.
  - On football it beats *k-medoids* and comes within 0.053 F1 of *k-means*.
  - On Karate Club both baselines score higher.

## Running time

Time per run in milliseconds, from the Colab session saved in the notebook (CPU only; *k-means* and *k-medoids*: mean of 20 runs).

| Network | Star | Star+ | *k-means* | *k-medoids* |
|---|---|---|---|---|
| Karate Club | 0.7 | 1.5 | 17.7 | 5.3 |
| Football | 6.3 | 10.3 | 67.7 | 42.1 |
| Political books | 4.7 | 6.8 | 27.1 | 13.7 |

On these networks, Star+ is 4 to 12 times faster than *k-means* and 2 to 4 times faster than *k-medoids*.

Run times change from one Colab session to the next, so a new run will give somewhat different times. The scores (F1, NMI, ARI, *Q*, groups found) do not change, because Star and Star+ are deterministic and the baselines use fixed seeds.

On LFR benchmark graphs (μ = 0.3, average degree 15, n = 500 to 3000, median of 3 runs after a warm-up run), the measured growth slopes on log–log axes are:
- Star: 1.06
- Star+: 1.36
- *k-means*: 2.76
- *k-medoids*: 2.05

At 3000 nodes, Star+ takes 0.50 s, against 15.5 s for *k-medoids* and 28.0 s for *k-means*.

## Complexity

| Method | Time | Memory |
|---|---|---|
| Star | O(n log n + m) | O(n + m) |
| Star+ | O(n log n + m) + O(S·m + T·m log n) | O(n + m) |
| *k-means* | O(R·t·k·n²) | O(n²) |
| *k-medoids* | O(n(n + m)) + O(R·t·n²) | O(n²) |

Here S is the total number of sweeps, T the number of rounds, R the number of restarts (10) and t the number of iterations per restart. There is no proven bound on S and T, so the notebook measures them.

## Limitations

- The three networks are small (34 to 115 nodes). The results show a pattern, not a ranking.
- The ground truth is only one view of a network. For example, three groups on Karate Club are not necessarily wrong.
- Modularity has a resolution limit and can merge small groups. This may explain why Star+ finds 10 groups on football instead of 12, but we did not test it.

