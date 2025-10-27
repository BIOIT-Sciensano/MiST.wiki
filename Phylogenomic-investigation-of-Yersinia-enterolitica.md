This tutorial demonstrates how to perform a **cgMLST-based phylogenomic investigation** on multiple *Yersinia 
enterocolitica* strains using MiST and the **EnteroBase cgMLST scheme**.

## 1. Retrieve the test data

This example uses data from [Savin et al. (2025)](https://pubmed.ncbi.nlm.nih.gov/40613128/), which describes a cross-border *Yersinia enterocolitica* 
outbreak.
A *Y. enterocolitica* reference genome is also included as an **outgroup** (GCA_000253175.1).

Download the assemblies using curl:

```bash
curl -L -o GCA_000253175.1.fasta "https://www.ebi.ac.uk/ena/browser/api/fasta/GCA_000253175.1?download=true&gzip=false"
curl -L -o GCA_051889295.1.fasta "https://www.ebi.ac.uk/ena/browser/api/fasta/GCA_051889295.1?download=true&gzip=false"
curl -L -o GCA_051896555.1.fasta "https://www.ebi.ac.uk/ena/browser/api/fasta/GCA_051896555.1?download=true&gzip=false"
curl -L -o GCA_051897415.1.fasta "https://www.ebi.ac.uk/ena/browser/api/fasta/GCA_051897415.1?download=true&gzip=false"
curl -L -o GCA_051898215.1.fasta "https://www.ebi.ac.uk/ena/browser/api/fasta/GCA_051898215.1?download=true&gzip=false"
```

## 2. Download the cgMLST scheme

We will use the **EnteroBase *Yersinia* cgMLST v1** scheme.

List available schemes from EnteroBase:
```bash
mist list --downloader enterobase | grep -i yersinia
```

Expected output:

```
Yersinia.Achtman7GeneMLST      https://enterobase.warwick.ac.uk/schemes/Yersinia.Achtman7GeneMLST/
Yersinia.McNally               https://enterobase.warwick.ac.uk/schemes/Yersinia.McNally/
Yersinia.cgMLSTv1              https://enterobase.warwick.ac.uk/schemes/Yersinia.cgMLSTv1/
Yersinia.wgMLST                https://enterobase.warwick.ac.uk/schemes/Yersinia.wgMLST/
```

Download the cgMLSTv1 scheme (with debug mode enabled to show progress):

```bash
mist download \
  --downloader enterobase \
  --url https://enterobase.warwick.ac.uk/schemes/Yersinia.cgMLSTv1/ \
  --output download_cgmlst-tmp \
  --debug
```

## 3. Build the MiST index

```bash
mist index --fasta-list download_cgmlst-tmp/fasta_list.txt --output yersinia_cgmlst --threads 16
```

## 4. Call alleles for each genome

```bash
for fasta in *.fasta; do
  mist call --fasta $fasta --out-json $fasta.json --out-tsv $fasta.tsv --db yersinia_cgmlst --threads 4
done
```

**💡 Tip**: For larger datasets, consider using a workflow manager such as Snakemake or Nextflow to parallelize and 
manage the analysis.

## 5. Create the allele and distance matrices

Compute allele matrices and pairwise genetic distances:

```
mist dists *.json
```

The resulting `distances.tsv` file shows pairwise cgMLST distances:

| ID                     | GCA_000253175.1.fasta   | GCA_051889295.1.fasta  | GCA_051896555.1.fasta  | GCA_051897415.1.fasta  | GCA_051898215.1.fasta   |
|------------------------|-------------------------|------------------------|------------------------|------------------------|-------------------------|
| GCA_000253175.1.fasta  | 0                       | 938                    | 938                    | 938                    | 938                     |
| GCA_051889295.1.fasta  | 938                     | 0                      | 0                      | 0                      | 1                       |
| GCA_051896555.1.fasta  | 938                     | 0                      | 0                      | 0                      | 1                       |
| GCA_051897415.1.fasta  | 938                     | 0                      | 0                      | 0                      | 1                       |
| GCA_051898215.1.fasta  | 938                     | 1                      | 1                      | 1                      | 0                       |


## 6. Build the minimum spanning tree

If you have [GrapeTree](https://github.com/achtman-lab/GrapeTree) installed, you can build the minimum spanning tree:

```bash
grapetree --profile allele_matrix.tsv --method MSTreeV2
```

This will generate a Minimum Spanning Tree (MST) illustrating the genetic relationships between outbreak isolates and 
the reference strain.

The figure below shows that the outbreak strains form a distinct cluster, clearly separated from the reference genome, with no more than one allele difference among the outbreak isolates.

<img width="512" height="213" alt="{E21B17F8-04B2-44FD-B135-F02C9DB83C76}" src="https://github.com/user-attachments/assets/05a3d01d-557e-4c44-9344-845de377b100" />
