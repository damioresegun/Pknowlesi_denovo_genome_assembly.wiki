### Processing
- You will need a GPU in order to carry out basecalling! CPU only basecalling while available for Guppy is simply too slow for this pipeline. This pipeline was developed using an NVIDIA GTX1060 with 6GB of VRAM. 
- Other NVIDIA GPUs are likely to work as long as they have at least **NVIDIA driver version 455 and NVIDIA compute version 6.1**. It is advised that you follow the guppy installation guide on the Oxford Nanopore Community website

### Conda
- First and foremost, you will need conda in order to install the vast majority of tools used in this pipeline
- The yaml files "Main_pipeline.yml", "Medaka_env.yml", "Blobtools_env.yml", "Quast_env.yml", "Pomoxis_env.yml" contain lists of tools and the versions which have been tested with this build of the pipeline.
- Install with `conda env update -n test_env --file pipeline.yml`
- In some cases, the conda yaml installation may not work due to unsolvable conflicts. If this occurs, here are the tools and versions you can download from conda.
  - Note: I would suggest installing the tools in different environments as stated below in the order stated
  - Main pipeline environment
      | **Tools**      | **Version** |
      | -------------- | ----------- |
      | qcat           | 1.1.0       |
      | samtools       | 1.11        |
      | minimap2       | 2.17        |
      | pigz           | 2.5         |
      | assembly-stats | 1.0.1       |
      | porechop       | 0.2.4       |
      | pilon          | 1.23        |
      | racon          | 1.4.20      |
      | flye           | 2.8.3       |
      | jellyfish      | 2.2.10      |
      | bedtools       | 2.30        |
      | ragtag         | 1.1.1       |
      | bioawk         | 1.0         |
      | seqkit         | 0.15.0      |
      | bwa            | 0.7.17      |
      | dos2unix       | 7.4.1       | 
  - Blobtools environment
      | **Tools** | **Version** |
      | --------- | ----------- |
      | python    | 2.7         | 
      | blobtools | 1.1.1       |
      | minimap2  | 2.17        |
      | samtools  | 1.11        |
  - Medaka environment
      | **Tools** | **Version** |
      | --------- | ----------- |
      | medaka    | 1.1.1       |
  - Pomoxis environment
      | **Tools** | **Version** |
      | --------- | ----------- |
      | pomoxis   | 0.2.5       |
  - Quast environment
      | **Tools** | **Version** |
      | --------- | ----------- |
      | quast     | 5.0.2       | 
  - RepeatMasking environment
      | **Tools**     | **Version** |
      | ------------- | ----------- |
      | repeatmasker  | 4.1.1       |
      | repeatmodeler | 2.0.1       |
      | cd-hit        | 4.8.1       |
      | genometools   | 1.6.1       |
      | bedtools      | 2.30        |
      | transposonPSI | 1.0         |
      | minimap2      | 2.17            |

### Other tools not on Conda
- **Guppy**: Down and install the version which suits your preference from the Nanopore Community site. This pipeline has been tested with **version 4.0.15**
- **Busco** docker image:
``` bash
docker pull ezlabgva/busco:v5.0.0_cv1
docker run -u $(id -u) -v $(pwd):/busco_wd ezlabgva/busco:v5.0.0_cv1
```
- Download and install [BLAST+](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/) package 
- Ensure that the BLAST bin and BLAST databases (particularly nt) are in your $PATH

- These packages have been tested to work together although more recent version may result in breakage
- There are also tools which cannot be found on Conda
  - [CENSOR](https://www.girinst.org/censor/)
  - [OneCodeToFindThemAll](http://doua.prabi.fr/software/one-code-to-find-them-all)
  - [Companion](http://companion.gla.ac.uk/)