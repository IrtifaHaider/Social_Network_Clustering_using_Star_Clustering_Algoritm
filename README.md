# Experimental Evaluation of the ISOCD Algorithm

This work evaluates the **ISOCD** (Incremental / Online Star Community Detection) algorithm. The entire evaluation is divided into three phases.

---

## Phase-1: Static Evaluation

### What was done:
- Several classical networks (Karate, Les Misérables, Davis, Florentine) along with LFR benchmark graphs (μ = 0.1, 0.3, 0.5) were used.
- Two variants of ISOCD (`k=0.25` and `k=0.0`) were compared against Original Star clustering, Louvain, Label Propagation, and Greedy Modularity.
- Metrics used: **Modularity**, **Coverage**, **NMI** (where ground truth is available), runtime, and number of communities.

### Why it was done:
To assess how well ISOCD detects communities in a static setting (when the full graph is available at once). In particular, to understand the effect of the adaptive hub threshold (`k`) and to compare its performance against standard community detection methods.

---

## Phase-2: Dynamic / Incremental Evaluation

### What was done:
- Larger LFR graphs (n=800, μ=0.1/0.3/0.5) were used, with nodes arriving one by one in a stream.
- An initial seed set of nodes (40%) was used to build offline communities, after which the remaining nodes were assigned online using the `assign_new_node` rule.
- Metrics: Incremental Q vs Full Q, **Drift** (|ΔQ|), **NMI** (Inc vs Full), **Speedup** (Full time / Online time), and growth in the number of communities.
- Sensitivity analysis with respect to the parameter τ (tau).

### Why it was done:
Many real-world networks (social media, traffic, etc.) are streaming or dynamic. The goal is to check whether good community quality can be maintained and computational cost reduced by assigning only new nodes online, instead of re-clustering the entire graph from scratch every time.

---

## Phase-3: Scalability & Robustness

### What was done:

1. **Size scaling** (n from 250 to 2000):
   - Runtime (Online vs Full)
   - Speedup vs Size
   - Drift and NMI vs Size

2. **Effect of arrival order**:
   - Nodes arriving in Random, Preferential, and BFS order — impact on Inc Q, Drift, and NMI.

3. **Noise robustness**:
   - Random edges were added to the graph (0% to 30%) to observe how quality and Drift degrade under noise.

### Why it was done:
- To test whether the algorithm scales to larger graphs (scalability).
- To measure how sensitive the results are to the order in which nodes arrive.
- To evaluate how stable the method remains when the graph contains noise or extra edges (robustness).
