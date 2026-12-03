---
authors:
- mz
---
(data-retrieval)=
# Data retrieval
The dataset used in this tutorial is available through the [NCBI Sequence Read Archive](https://www.ncbi.nlm.nih.gov/sra) (SRA). 
To retrieve it, we will use the [q2-fondue plugin](https://doi.org/10.1093/bioinformatics/btac639) for programmatic access to 
sequences and metadata from SRA; we only need to provide a list of accession IDs to download - q2-fondue will take care of 
the rest.

```{note}
You need to provide an e-mail address when running this command - this is required by the NCBI as a way to 
ensure they can contact you in case of any issues.
```

::::{aside}
:::{warning}
If this is the first time you are using q2-fondue, please make sure to have a look at the 
[q2-fondue documentation](https://github.com/bokulich-lab/q2-fondue#q2-fondue), particularly the section on configuring 
the [SRA Toolkit](https://github.com/bokulich-lab/q2-fondue#mandatory-configuration-for-all-three-options).
:::
::::

- download the files containing all the accession IDs and corresponding [metadata](https://news.rachis.org/en/latest/glossary/#term-metadata):
    ```{code} bash
    wget -O ids.tsv \
        https://raw.githubusercontent.com/bokulich-lab/moshpit-docs/main/docs/data/cocoa/ids.tsv
    ```
    ```{code} bash
    wget -O metadata.tsv \
        https://raw.githubusercontent.com/bokulich-lab/moshpit-docs/main/docs/data/cocoa/metadata.tsv
    ```
- create an [artifact cache](https://news.rachis.org/en/latest/glossary/#term-artifact-cache) in the current working directory:
    ```{code} bash
    mosh tools cache-create --cache cache
    ```
- [import](https://news.rachis.org/en/latest/glossary/#term-import) the file into an [artifact](https://news.rachis.org/en/latest/glossary/#term-artifact):
    ```{code} bash
    mosh tools cache-import \
        --type 'NCBIAccessionIDs' \
        --input-path ids.tsv \
        --cache cache \
        --key ids
    ```
- create the directory to store all the [visualizations](https://news.rachis.org/en/latest/glossary/#term-visualization) created during this tutorial:
    ```{code} bash
    mkdir results
    ```
- run the `get-all` [action](https://news.rachis.org/en/latest/glossary/#term-action) from the `fondue` plugin:
    :::{hint} With parsl parallelization
    :class: dropdown
    :open: true
    To make use of the parsl support built into the `fondue` plugin, you need to 
    prepare a parsl config first (see [here](#parsl) to learn more about parsl 
    parallelization and [here](#fetch) to learn about fetching large datasets). The 
    config could look like this (to run the action on an HPC):

    ```{code} bash
    :filename: fondue.config.toml
    [parsl]

    [[parsl.executors]]
    class = "HighThroughputExecutor"
    label = "default"
    
    [parsl.executors.provider]
    class = "SlurmProvider"
    scheduler_options = "#SBATCH --mem-per-cpu=4G --tmp=5GB"
    worker_init = "source ~/.bashrc && conda activate rachis-moshpit-2026.7"
    walltime = "6:00:00"
    nodes_per_block = 1
    cores_per_node = 1
    max_blocks = 14
    exclusive = false
    ```
  
    You can then run the action in the following way:
    ```{code} bash
    mosh fondue get-all \
        --i-accession-ids cache:ids \
        --p-email YOUR.EMAIL@domain.com \
        --p-threads 5 \
        --p-retries 5 \
        --o-paired-reads cache:reads_paired \
        --o-metadata cache:metadata \
        --o-single-reads cache:reads_single \
        --o-failed-runs cache:failed_runs \
        --parallel-config fondue.config.toml \
        --verbose
    ```
    :::

    :::{note} Without parallelization
    :class: dropdown
    ```{code} bash
    mosh fondue get-all \
        --i-accession-ids cache:ids \
        --p-email YOUR.EMAIL@domain.com \
        --p-threads 5 \
        --p-retries 5 \
        --o-paired-reads cache:reads_paired \
        --o-metadata cache:metadata \
        --o-single-reads cache:reads_single \
        --o-failed-runs cache:failed_runs \
        --verbose
    ```
    :::
