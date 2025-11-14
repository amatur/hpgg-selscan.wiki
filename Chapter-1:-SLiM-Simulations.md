# Tutorial: SLiM Simulations – Generating Genetic Data

Welcome to the `hpgg-selscan` tutorial! In this chapter, we start at the very beginning: creating the genetic data we’ll analyze later. Think of it as setting up a virtual lab to grow populations and observe how their genes change over time.

---

## Problem Context

Studying evolution in a real population can take thousands of generations. We want to investigate questions like:

- How does a beneficial mutation spread through a population?  
- How does genetic variation behave under neutral evolution (no selection)?  

**SLiM** (Simulating Evolution in Large Metapopulations) allows us to simulate these scenarios computationally. We define population size, reproduction rules, mutation rates, and selection pressures, and SLiM produces a detailed genealogical history for every gene in the population.

The main goal here is to generate **tree sequences** – compact representations of ancestral relationships for all individuals in a simulated population.

---

## Key Concepts

1. **SLiM Software:** Acts as a virtual evolution engine. You provide a `.slim` script with simulation instructions, and SLiM runs the experiment.  
2. **Evolutionary Scenarios:** Define the "rules" for the simulation:
   - **Constant Population Size**: Individuals remain constant in number.  
   - **Neutral Evolution**: Genetic changes occur randomly.  
   - **Selective Sweeps**: Beneficial mutations spread quickly.  
   - **Background Selection (BGS)**: Deleterious mutations reduce genetic variation.  
3. **Genealogical Trees (Tree Sequences):** Output files that capture the ancestry of all genes in the simulation. These are the primary data for later analyses.

---

## Running a SLiM Simulation

We typically use two files:

- **SLiM Script (`.slim`)** – Contains the simulation instructions (population size, mutation rates, selection, etc.).  
- **Shell Script (`.sh`)** – Executes the SLiM program on your computer or HPC cluster, managing resources and environment setup.

### Example Shell Script

```bash
#!/bin/bash
#SBATCH --job-name=neutral_sim
#SBATCH --time=01:00:00

# Activate SLiM environment
source $(conda info --base)/etc/profile.d/conda.sh
conda activate slim-env

# Create output directory
mkdir -p ../output/neutral_sim

# Run SLiM simulation
slim 1_constant_neutral.slim
