## Overview
This wiki is designed to work as a kind of manual which can hopefully take you through the major steps of the pipeline.
A pipeline to take input data from raw nanopore reads to being ready for manual or automated annotation. 
It is important to note that while this pipeline automates alot of commands, it cannot automate everything. 
User input is needed at various points to confirm which branch of the pipeline to follow as well as when to continue at certain 'break-points'
I'm hoping that this has been fairly prepped in a fairly straight-forward manner that is somewhat approachable
However, if you want to tweak the script, the vast majority is written in Bash with some secondary scripts in python.
Please be aware that the first portion of this script is tuned for barcoded ONT sequencing reads however, it is possible to use non-barcoded ONT sequenced read. 
<!-- toc -->

- [P.knowlesi de novo genome assembly](#Pknowlesi-de-novo-genome-assembly)
  * [Overview](#Overview)
  * [How to Cite](#How-to-Cite)
  * [Data Access](#Data-Access)
  * [Installation](#Installation)
    + [Processing](#Processing)
    + [Conda](#Conda)
    + [Other tools not on Conda](#Other-tools-not-on-Conda)
  * [Script and Pipeline Preparation](#Script-and-Pipeline-Preparation)
  * [Pipeline](#Pipeline)
    + [Data Preparation](#Data-Preparation)
    + [Basecalling](#Basecalling)
    + [Demultiplexing](#Demultiplexing)
    + [Adapter Removal](#Adapter-Removal)
    + [Checks](#Checks)
    + [De Novo Assembly](#De-Novo-Assembly)
      - [Alignment](#Alignment)
      - [De novo assembly](#De-novo-assembly)
    + [Genome size estimation](#Genome-size-estimation)
      - [Known issue:](#Known-issue)
    + [Decontamination](#Decontamination)
      - [Known Issues:](#Known-Issues)
    + [Correction and Polishing](#Correction-and-Polishing)
      - [Racon Polishing](#Racon-Polishing)
      - [Medaka Correction](#Medaka-Correction)
      - [Pilon Correction](#Pilon-Correction)
        * [Known Issue](#Known-Issue)
    + [[Optional *but recommended*]: Apicoplast and Mitochondrial Separation](#Optional-but-recommended-Apicoplast-and-Mitochondrial-Separation)
      - [Remove API and MIT](#Remove-API-and-MIT)
      - [Circularisation and Completion](#Circularisation-and-Completion)
    + [RepeatMasking](#RepeatMasking)
      - [Known issues](#Known-issues)
    + [De-chimerisation](#De-chimerisation)
    + [Quality Assessment](#Quality-Assessment)
      - [QUAST](#QUAST)
      - [BUSCO](#BUSCO)
      - [Pomoxis](#Pomoxis)
      - [Assembly-stats](#Assembly-stats)
    + [Ready for annotation](#Ready-for-annotation)
  * [FAQ](#FAQ)
    + [Why do I have to use so many different conda environments?](#Why-do-I-have-to-use-so-many-different-conda-environments)
    + [I haven’t used barcodes. What do I do?](#I-haven’t-used-barcodes-What-do-I-do)
    + [Something is broken](#Something-is-broken)
  * [Acknowledgements](#Acknowledgements)
  * [References/Sources/Links to Tools](#ReferencesSourcesLinks-to-Tools)
## Data Access
The completed genomes generated from this pipeline was uploaded to ... with accession code...

## How to Cite

## Acknowledgements
- Dr Peter Thorpe helped in various parts of the pipeline development; in particular the repeatmasking process; providing scripts to start off with and adapt
- Amir Szitenberg for his repeatmasking cookbook which is the backbone for the in-depth repeatmasking process utilised in this pipeline
- Dr Janet Cox-Singh helped in guiding the biological necessities required for this pipeline
## Contact
- Email: dro@st-andrews.ac.uk
- Alternative Email: damioresegun@gmail.com
- Twitter: @dami_oresegun