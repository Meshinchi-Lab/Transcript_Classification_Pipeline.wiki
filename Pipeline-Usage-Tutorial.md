# Transcript Classification Walk-Through
_Logan Wallace_
_4.10.2024_

This Page is meant to give a working example of how a lab member can use this pipeline on the HPC at Fred Hutch to perform transcript classification on PacBio long read RNA sequencing data. 

## Background

None of the following information will be comprehensive but should give someone a working understanding of how this pipeline operates and will point to resources I have found useful.

### The Project

As part [Gabriella Miller Kids First X01 Project](https://commonfund.nih.gov/kidsfirst/2023X01projects#FY23_Meshinchi) the Meshinchi lab was awarded funding for PacBio long read sequencing of many patient samples to investigation of germline and somatic variants relevant to childhood AML, Down-Syndrome AML and TAM. Currently, we have RNAseq from nearly 60 individual patient samples. 

We can leverage PacBio's long reads, which (in contrast to short read technologies) mostly capture full length transcripts, to investigate potential neoantigens present in pediatric AML by looking for novel and or differentially expressed transcript isoforms in the transcriptomes of these patient samples and comparing them to non-disease state sample transcriptomes.  

### Isoseq and Pigeon

To perform isoform classification, we employ the [Isoseq](https://isoseq.how/) suite of tools, including the [Pigeon Classifier](https://isoseq.how/classification/pigeon.html). A tool for classification of long read transcripts from PacBio data. Isoseq tools will allow us to start from a 'raw' bam file, clean them, align them to a reference, group them according to exon similarity and categorize them based on their exon structure. 

![](https://github.com/Meshinchi-Lab/Transcript_Classification_Pipeline/blob/main/images/classification.png)

[Classification Categories](https://isoseq.how/classification/categories)

### The Pipeline

This pipeline is written using the the workflow manager Nextflow (DSL2) and is intended to be run on the Fred Hutch HPC within a conda environment. It uses a main.nf script which relies on module scripts to build a full workflow. It can be thought of similar to functionalizing workflows in Python, where the main workflow is made much more interpretable when it is separated into component functions, but here the functions are full scripts themselves. 

There are a ton of great resources for learning about Nextflow, not least of which is the [SciWiki](https://sciwiki.fredhutch.org/hdc/workflows/workflow_background/), which has lots of great information for troubleshooting and details specific to running on our HPC. Data scientists here at The Hutch have provided template examples and I used [this](https://github.com/FredHutch/workflow-template-nextflow/tree/main) one in particular to create the outline for this pipeline. The workflow-managers channel on the FH-data slack channel is also a great resource to query when troubleshooting. Of course, nothing is a replacement for the actual [documentation](https://www.nextflow.io/docs/latest/index.html) and Nextflow's is particularly good!

## Walk Through

1. First, you should have a collection of bam files which are 'raw' from the PacBio sequencer but have been run through 'ccs'. This collection of data is typically large so a good place to store it is the _scratch_ drive. 

If you need to check to see if your bam files are in the appropriate state, you can make use of `samtools view -H` which will yield something like this;

@PG     ID:pbmm2        PN:pbmm2        VN:1.13.0 (commit v1.13.0-2-gbcd99f5)   CL:pbmm2 align --preset ISOSEQ --sort 6400-SM-0120.bam Homo_sapiens.GRCh38.dna.primary_assembly.fa PAUZRY.pbmm2mapped.bam 

The @PG stands for program and indicates which commands have been run on our file. In the above file, I can see that pbmm2 was used to align this bam file and I can even find the command line argument which was run to generate it. We are looking for 'ccs' and nothing else to have been run on your input bam files. 

2. Clone this repository down to where you want it

`git clone `