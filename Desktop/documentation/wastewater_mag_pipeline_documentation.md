# Wastewater MAG + nif Gene Pipeline Documentation

## Project goal
Genome-resolved metagenomic analysis of wastewater to identify nitrogen-fixation-associated genes in metagenome-assembled genomes (MAGs).

## Dataset
- Dataset name: Wastewater shotgun metagenomic dataset
- SRA accession: `SRR6231131`
- Type: paired-end Illumina shotgun metagenomics

## Suggested project structure
```bash
mkdir -p wastewater_mag_project/{raw_data,qc,trimmed,assembly,mapping,bins,checkm,taxonomy,annotation,nif_results,scripts,logs}
cd wastewater_mag_project
```

Directory layout:
```text
wastewater_mag_project/
├── raw_data/
├── qc/
├── trimmed/
├── assembly/
├── mapping/
├── bins/
├── checkm/
├── taxonomy/
├── annotation/
├── nif_results/
├── scripts/
└── logs/
```

## Conda environments used
Because several tools conflicted with each other, separate environments are recommended.

### 1) Main MAG pipeline environment
Used for download, QC, trimming, assembly, mapping, binning, and CheckM.

```bash
conda create -n mag-nif-java -c conda-forge -c bioconda \
  sra-tools fastqc multiqc fastp megahit bowtie2 samtools metabat2 checkm-genome
conda activate mag-nif-java
```

Main tools installed in this environment:
- `sra-tools`
- `fastqc`
- `multiqc`
- `fastp`
- `megahit`
- `bowtie2`
- `samtools`
- `metabat2`
- `checkm-genome`

### 2) GTDB-Tk environment
Used only for taxonomy classification.

```bash
conda create -n gtdbtk2 --solver classic -c conda-forge -c bioconda python=3.10 gtdbtk=2
conda activate gtdbtk2
```

### 3) Prokka environment
Used only for annotation.

```bash
conda create -n prokka_env -c conda-forge -c bioconda prokka
conda activate prokka_env
```

## Important dependency notes from this project
### MetaBAT2 depth tool
`jgi_summarize_bam_contig_depths` comes with `metabat2` and is required for depth calculation.

### CheckM
Use `checkm-genome` in conda. Because bin files end in `.fa`, CheckM must be run with `-x fa`.

### GTDB-Tk
GTDB-Tk requires a large external database. The automatic downloader may fail depending on version. Use a dedicated environment and configure `GTDBTK_DATA_PATH` correctly.

### Prokka
Prokka had Perl dependency issues in the main environment. A dedicated `prokka_env` solved this cleanly.

## Step-by-step workflow

### Step 0: Create project folders
```bash
mkdir -p wastewater_mag_project/{raw_data,qc,trimmed,assembly,mapping,bins,checkm,taxonomy,annotation,nif_results,scripts,logs}
cd wastewater_mag_project
```

### Step 1: Download the data
Activate main environment:
```bash
conda activate mag-nif-java
```

Commands:
```bash
prefetch SRR6231131
fasterq-dump SRR6231131 --split-files -O raw_data
gzip raw_data/*.fastq
```

Expected output:
```text
raw_data/SRR6231131_1.fastq.gz
raw_data/SRR6231131_2.fastq.gz
```

### Step 2: Quality control
```bash
fastqc raw_data/*.gz -o qc
multiqc qc -o qc
```

Purpose:
- FastQC checks raw read quality.
- MultiQC combines QC reports into one summary report.

### Step 3: Read trimming
```bash
fastp \
  -i raw_data/SRR6231131_1.fastq.gz \
  -I raw_data/SRR6231131_2.fastq.gz \
  -o trimmed/clean_R1.fastq.gz \
  -O trimmed/clean_R2.fastq.gz \
  -h qc/fastp.html \
  -j qc/fastp.json
```

### Step 4: Assembly
```bash
megahit \
  -1 trimmed/clean_R1.fastq.gz \
  -2 trimmed/clean_R2.fastq.gz \
  -o assembly
```

Main output:
```text
assembly/final.contigs.fa
```

### Step 5: Map reads back to contigs
```bash
bowtie2-build assembly/final.contigs.fa assembly/contigs_index

bowtie2 \
  -x assembly/contigs_index \
  -1 trimmed/clean_R1.fastq.gz \
  -2 trimmed/clean_R2.fastq.gz \
  -S mapping/aln.sam \
  -p 8

samtools view -bS mapping/aln.sam > mapping/aln.bam
samtools sort mapping/aln.bam -o mapping/sorted.bam
rm -f mapping/aln.sam
```

Notes:
- The warning `Failed to launch x86-64-v3 version, staying with default` is harmless.
- The SAM file can become very large. Convert to BAM and remove SAM afterward.

### Step 6: Depth calculation
```bash
jgi_summarize_bam_contig_depths \
  --outputDepth mapping/depth.txt \
  mapping/sorted.bam
```

### Step 7: MAG binning
```bash
metabat2 \
  -i assembly/final.contigs.fa \
  -a mapping/depth.txt \
  -o bins/bin
```

Expected outputs:
```text
bins/bin.1.fa
bins/bin.2.fa
...
```

### Step 8: MAG quality assessment with CheckM
```bash
checkm lineage_wf -x fa -t 8 bins/ checkm/
```

Optional summary:
```bash
checkm qa checkm/lineage.ms checkm/ -o 2 > checkm/checkm_summary.txt
```

Interpretation guideline:
- High completeness and low contamination indicate better MAG quality.

### Step 9: Taxonomy classification with GTDB-Tk
Activate taxonomy environment:
```bash
conda activate gtdbtk2
```

Set GTDB database path after database installation:
```bash
export GTDBTK_DATA_PATH=/path/to/gtdbtk_db
```

Run classification:
```bash
gtdbtk classify_wf \
  --genome_dir bins/ \
  --out_dir taxonomy/ \
  --cpus 8 \
  --extension fa
```

Then switch back when done:
```bash
conda activate mag-nif-java
```

### Step 10: Genome annotation with Prokka
Activate annotation environment:
```bash
conda activate prokka_env
```

Run annotation for all bins:
```bash
for file in bins/*.fa; do
  base=$(basename "$file" .fa)
  prokka "$file" --outdir annotation/$base --prefix $base --cpus 8
done
```

### Step 11: nif gene screening
```bash
grep -r "nifH" annotation/ > nif_results/nifH.txt
grep -r "nifD" annotation/ > nif_results/nifD.txt
grep -r "nifK" annotation/ > nif_results/nifK.txt
```

Targeted inspection for a specific bin:
```bash
grep -r "nifH" annotation/bin.25/
grep -r "nifD" annotation/bin.25/
grep -r "nifK" annotation/bin.25/
```

## Actual finding from this run
From the annotation results, `bin.25` contained `nifH` and was annotated as nitrogenase iron protein. `nifD` and `nifK` were not detected in `bin.25`.

Interpretation:
- `bin.25`: partial nitrogen-fixation signal
- Strong claim of complete nitrogen fixation should not be made unless `nifD` and `nifK` are also supported

Recommended wording:
> bin.25 contains nifH, indicating possible nitrogen-fixation potential, but nifD and nifK were not detected, so evidence for a complete nitrogenase system is incomplete.

## Recommended result table template
```text
MAG      Taxonomy        nifH   nifD   nifK   Interpretation
bin.25   <from GTDB-Tk> yes    no     no     Partial nitrogen-fixation signal
```

## Ready-to-use scripts

### scripts/01_download.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p raw_data
prefetch SRR6231131
fasterq-dump SRR6231131 --split-files -O raw_data
gzip -f raw_data/*.fastq
```

### scripts/02_qc.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p qc
fastqc raw_data/*.gz -o qc
multiqc qc -o qc
```

### scripts/03_trim.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p trimmed qc
fastp \
  -i raw_data/SRR6231131_1.fastq.gz \
  -I raw_data/SRR6231131_2.fastq.gz \
  -o trimmed/clean_R1.fastq.gz \
  -O trimmed/clean_R2.fastq.gz \
  -h qc/fastp.html \
  -j qc/fastp.json
```

### scripts/04_assemble.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p assembly
megahit \
  -1 trimmed/clean_R1.fastq.gz \
  -2 trimmed/clean_R2.fastq.gz \
  -o assembly
```

### scripts/05_map.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p mapping
bowtie2-build assembly/final.contigs.fa assembly/contigs_index
bowtie2 \
  -x assembly/contigs_index \
  -1 trimmed/clean_R1.fastq.gz \
  -2 trimmed/clean_R2.fastq.gz \
  -S mapping/aln.sam \
  -p 8
samtools view -bS mapping/aln.sam > mapping/aln.bam
samtools sort mapping/aln.bam -o mapping/sorted.bam
rm -f mapping/aln.sam
```

### scripts/06_depth.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

jgi_summarize_bam_contig_depths \
  --outputDepth mapping/depth.txt \
  mapping/sorted.bam
```

### scripts/07_binning.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p bins
metabat2 \
  -i assembly/final.contigs.fa \
  -a mapping/depth.txt \
  -o bins/bin
```

### scripts/08_checkm.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p checkm
checkm lineage_wf -x fa -t 8 bins/ checkm/
checkm qa checkm/lineage.ms checkm/ -o 2 > checkm/checkm_summary.txt
```

### scripts/09_gtdbtk.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

: "${GTDBTK_DATA_PATH:?GTDBTK_DATA_PATH is not set}"
mkdir -p taxonomy
gtdbtk classify_wf \
  --genome_dir bins/ \
  --out_dir taxonomy/ \
  --cpus 8 \
  --extension fa
```

### scripts/10_prokka.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p annotation
for file in bins/*.fa; do
  base=$(basename "$file" .fa)
  prokka "$file" --outdir annotation/$base --prefix $base --cpus 8
done
```

### scripts/11_nif_search.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p nif_results
grep -r "nifH" annotation/ > nif_results/nifH.txt || true
grep -r "nifD" annotation/ > nif_results/nifD.txt || true
grep -r "nifK" annotation/ > nif_results/nifK.txt || true
```

## Optional SLURM templates

### scripts/run_megahit.slurm
```bash
#!/bin/bash
#SBATCH --job-name=megahit
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=24:00:00
#SBATCH --output=logs/megahit.%j.out
#SBATCH --error=logs/megahit.%j.err

source ~/.bashrc
conda activate mag-nif-java
bash scripts/04_assemble.sh
```

### scripts/run_metabat2.slurm
```bash
#!/bin/bash
#SBATCH --job-name=metabat2
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --output=logs/metabat2.%j.out
#SBATCH --error=logs/metabat2.%j.err

source ~/.bashrc
conda activate mag-nif-java
bash scripts/06_depth.sh
bash scripts/07_binning.sh
```

### scripts/run_checkm.slurm
```bash
#!/bin/bash
#SBATCH --job-name=checkm
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=24:00:00
#SBATCH --output=logs/checkm.%j.out
#SBATCH --error=logs/checkm.%j.err

source ~/.bashrc
conda activate mag-nif-java
bash scripts/08_checkm.sh
```

### scripts/run_prokka.slurm
```bash
#!/bin/bash
#SBATCH --job-name=prokka
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=24:00:00
#SBATCH --output=logs/prokka.%j.out
#SBATCH --error=logs/prokka.%j.err

source ~/.bashrc
conda activate prokka_env
bash scripts/10_prokka.sh
```

## Environment switching summary
```text
mag-nif-java -> download, QC, trim, assembly, mapping, depth, binning, CheckM
gtdbtk2      -> GTDB-Tk taxonomy
grokka_env   -> Prokka annotation
```

## Final notes
- Use separate environments for conflicting tools.
- Always specify `-x fa` for CheckM if bins end in `.fa`.
- GTDB-Tk requires a database path.
- A detected `nifH` gene alone suggests partial nitrogen-fixation potential, not confirmed complete nitrogen fixation.

