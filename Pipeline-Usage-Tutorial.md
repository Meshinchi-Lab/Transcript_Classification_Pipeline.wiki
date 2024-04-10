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

### The Pipeline



## Walk Through