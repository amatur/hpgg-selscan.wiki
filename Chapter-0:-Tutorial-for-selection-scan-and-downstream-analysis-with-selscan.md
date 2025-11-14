This project demonstrates how genetic variation evolves in simulated populations and how to analyze it to detect signals of natural selection. The workflow includes generating simulated data, processing genealogies, creating standardized variant files, and performing selection scans using widely used statistical methods. The workflow is designed to run efficiently on high-performance computing clusters.   

*Some sections of this tutorial were drafted with the assistance of ChatGPT (OpenAI).*  

---

## Workflow Overview

```mermaid
flowchart TD
    Sim["Run Population Simulations"]
    Proc["Process Genealogies & Add Mutations"]
    VCF["Prepare Variant Files (VCF)"]
    Subsample["Subsample Haplotypes"]
    SingleScan["Single-Population Selection Analysis"]
    CrossScan["Cross-Population Selection Analysis"]
    HPC["Submit Jobs to HPC Scheduler"]

    HPC --> Sim
    Sim --> Proc
    Proc --> VCF
    VCF --> Subsample
    Subsample --> SingleScan
    Subsample --> CrossScan.   

