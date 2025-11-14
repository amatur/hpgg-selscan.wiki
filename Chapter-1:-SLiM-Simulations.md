# Chapter 1: SLiM Simulations

Welcome to the `hpgg-selscan` project tutorial! We're starting at the very beginning, learning how to create the genetic data we'll analyze later. Think of this first step as setting up a virtual laboratory to grow populations and observe how their genes change over many generations.

### What Problem Are We Solving?

Imagine you want to study how a new, beneficial mutation spreads through a population, or how genetic variation is affected when there's no selection pressure. In a real lab, this would take thousands of generations and immense resources. This is where **SLiM Simulations** come in!

SLiM (Simulating Evolution in Large Metapopulations) is a powerful program that lets us create virtual populations and run "experiments" on them. We define the rules: how many individuals, how they reproduce, how often mutations occur, and whether certain genetic changes are beneficial or harmful. SLiM then simulates evolution based on these rules, giving us a detailed history of the population's genetic makeup.

The goal of this chapter is to understand how we use SLiM to generate these simulated genetic histories, specifically focusing on creating raw **genealogical trees**. These trees are like super-detailed family trees for every gene in our virtual population.

### Key Concepts

Let's break down the core ideas:

1.  **SLiM (Simulating Evolution in Large Metapopulations):** This is the software we use. It's like your "virtual evolution engine." You give it a script (a set of instructions), and it runs the simulation.
2.  **Evolutionary Scenarios:** These are the "rules" or "storylines" for our simulation. We can tell SLiM to simulate:
    *   **Constant Population Size:** The number of individuals stays the same.
    *   **Neutral Evolution:** Genetic changes happen randomly, without any advantage or disadvantage.
    *   **Selective Sweeps:** A beneficial mutation appears and rapidly spreads through the population because it helps individuals survive or reproduce better.
    *   **Background Selection (BGS):** Harmful mutations are constantly removed, which reduces overall genetic variation even in nearby neutral regions.
    These scenarios allow us to test different hypotheses about how evolution shapes genetic patterns.
3.  **Genealogical Trees (Tree Sequences):** The main output of our SLiM simulations. Instead of just a list of genetic differences, SLiM provides a compact representation of the full ancestry of all individuals, called a "tree sequence." Imagine tracing every gene back through its ancestors – that's what a tree sequence captures!

### How to Run a SLiM Simulation

To run a SLiM simulation, we typically use two types of files:

*   **SLiM Script (`.slim` file):** This is the core "recipe" for your evolutionary scenario. It tells SLiM what kind of population to create, how many generations to run, mutation rates, selection coefficients, etc.
*   **Shell Script (`.sh` file):** This script is a set of instructions for your computer (often a high-performance computing cluster like SLURM) to actually run the SLiM program using your `.slim` recipe. It handles setting up the environment, allocating resources, and executing SLiM.

Let's look at a simplified example of a shell script that runs a neutral simulation with a constant population size:

```bash
#!/bin/bash
#SBATCH --job-name=constant_neutral # Name for your job
#SBATCH --time=01:00:00             # Max time for the job

# 1. Prepare your virtual lab tools
source $(conda info --base)/etc/profile.d/conda.sh
conda activate test-slim

# 2. Create an output folder
mkdir -p ../output/1_constant_neutral

# 3. Run the SLiM experiment!
slim 1_constant_neutral.slim
```
*Explanation:*

1.  `#!/bin/bash`: This tells your computer to run the script using the Bash shell.
2.  `#SBATCH --job-name=...` and `#SBATCH --time=...`: These are special instructions for a system called SLURM (a job scheduler on many research computing clusters). They tell SLURM how to manage your simulation, like giving it a name and setting a time limit. We'll learn more about SLURM in [SLURM Job Submission](07_slurm_job_submission_.md).
3.  `source $(conda info --base)/etc/profile.d/conda.sh` and `conda activate test-slim`: These lines set up your "virtual lab environment." `conda` is a tool that helps manage software packages. Here, it activates a specific environment named `test-slim` which contains the SLiM software.
4.  `mkdir -p ...`: This command simply creates a folder where your simulation's output will be saved.
5.  `slim 1_constant_neutral.slim`: This is the crucial command! It tells the SLiM program to run the simulation defined in the file `1_constant_neutral.slim`.

When this script runs, SLiM will execute the instructions in `1_constant_neutral.slim`, simulate evolution, and produce a **tree sequence file** (usually with a `.trees` extension) as its main output. This file contains the entire genealogical history of your simulated population.

### What Happens Inside? (Simplified Walkthrough)

Let's trace the steps when you decide to run a SLiM simulation:

```mermaid
sequenceDiagram
    participant You
    participant SLURM (Job Scheduler)
    participant Your Computer
    participant Conda (Environment Manager)
    participant SLiM (Simulation Software)

    You->>SLURM (Job Scheduler): "Please run my SLiM simulation script!"
    Note over You, SLURM (Job Scheduler): (You submit the .sh file)
    SLURM (Job Scheduler)-->>Your Computer: "OK, computer, run this script for me!"
    Your Computer->>Conda (Environment Manager): "Activate the 'test-slim' environment."
    Note over Your Computer, Conda (Environment Manager): (Loads necessary SLiM tools)
    Conda (Environment Manager)-->>Your Computer: "Environment ready!"
    Your Computer->>SLiM (Simulation Software): "Run the 1_constant_neutral.slim recipe."
    SLiM (Simulation Software)-->>SLiM (Simulation Software): Simulates evolution for thousands of generations
    Note over SLiM (Simulation Software): Creates individuals, applies mutations, selection, etc.
    SLiM (Simulation Software)-->>Your Computer: "Here's the genetic history (.trees file)!"
    Your Computer-->>You: "Simulation finished. Output saved!"
```

The `.slim` file itself is written in a language similar to R or JavaScript. It defines the population structure, demographic events (like population size changes), mutation rates, recombination rates, and any selective pressures. For instance, a scenario for a "selective sweep" would involve defining a beneficial mutation and how strongly it helps individuals survive.

You'll encounter various `.slim` files in `hpgg-selscan`, each setting up a different evolutionary story:

| SLiM File Example         | Scenario Described                                | Key Evolutionary Feature                  |
| :------------------------ | :------------------------------------------------ | :---------------------------------------- |
| `1_constant_neutral.slim`   | Constant population size, no selection            | Baseline (neutral) evolution              |
| `2_constant_sweep.slim`     | Constant population size, beneficial mutation     | Positive selection (selective sweep)      |
| `1_bgs_burnin.slim`         | Initial phase for Background Selection            | Establishes genetic variation under BGS   |
| `2_bgs_neutral.slim`        | Population under BGS, no new selection            | Neutral evolution with reduced variation  |
| `3_bgs_sweep.slim`          | Population under BGS, beneficial mutation         | Sweep in a context of background selection |

Each of these scripts guides SLiM to produce a unique set of genealogical trees that reflect the specified evolutionary forces. These trees are the raw data for all our subsequent analyses.

### Conclusion

In this chapter, you've learned that **SLiM Simulations** are our way of generating realistic genetic data under various evolutionary scenarios, like neutral evolution or selective sweeps. We use `.slim` scripts as our "recipes" and `.sh` scripts to run them on our computers. The primary output of these simulations is a "genealogical tree" or "tree sequence" which captures the detailed ancestral relationships of genes in our simulated populations.

This raw tree sequence data is incredibly rich, but it often needs further processing before we can analyze it. In the next chapter, we'll dive into how we refine these raw genealogical trees through a process called [Tree Sequence Post-Processing (Recapitation & Mutation)](02_tree_sequence_post_processing__recapitation___mutation__.md) to make them ready for downstream selection scans.

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/amatur/hpgg-selscan/blob/f1721711d2fd1810bc3d06a6a3d05405d766b927/1_constant/1_constant_neutral.sh), [[2]](https://github.com/amatur/hpgg-selscan/blob/f1721711d2fd1810bc3d06a6a3d05405d766b927/1_constant/2_constant_sweep.sh), [[3]](https://github.com/amatur/hpgg-selscan/blob/f1721711d2fd1810bc3d06a6a3d05405d766b927/2_bgs/1_bgs_burnin.sh), [[4]](https://github.com/amatur/hpgg-selscan/blob/f1721711d2fd1810bc3d06a6a3d05405d766b927/2_bgs/2_bgs_neutral.sh), [[5]](https://github.com/amatur/hpgg-selscan/blob/f1721711d2fd1810bc3d06a6a3d05405d766b927/2_bgs/3_bgs_sweep.sh), [[6]](https://github.com/amatur/hpgg-selscan/blob/f1721711d2fd1810bc3d06a6a3d05405d766b927/4_bgs_xp/1_bgs_xp.sh)</sup></sub>