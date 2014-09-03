You can learn how to use some of the most important features in this 5-minutes tutorial. It is assumed that you have HPG Aligner installed, otherwise please visit the [Downloads](Downloads-and-installation) section in order to install the binaries or to compile the source code.

To run this worked example you also need:

* A small FASTQ paired-end dataset from Chromosome 20: [test_paired_chr20.tar.gz](../datasets/test_paired_chr20.tar.gz)
* Human chromosome 20 reference sequence: [homo_sapiens.grch37.70.dna.chromosome.20.fa.tar.gz](../datasets/homo_sapiens.grch37.70.dna.chromosome.20.fa.tar.gz)

#### Preparing the environment

Create a folder and download there the compressed FASTQ genomic DNA dataset and human chromosome, then uncompress those files:

    mkdir aligner-tutorial
    cd aligner-tutorial
    tar zxvf test_paired_chr20.tar.gz
    tar zxvf Homo_sapiens.GRCh37.70.dna.chromosome.20.fa.tar.gz

HPG Aligner binary is assumed to be in the same directory than data in this tutorial, so copy it into the folder. Now you should have these files:

    test_1.fq
    test_2.fq
    Homo_sapiens.GRCh37.70.dna.chromosome.20.fa


#### Building the index

Before mapping we need to create the index. HPG Aligner is the fastest tool creating index, we use multi-thread implementation to speed up this process, this process may take some time and need a lot memory depending on the size of the genome. You should not have any problem with this chromosome. You need to execute the **_build-sa-index_** command and specify the FASTA genome and the output directory for the index:

    mkdir chr20-index
    ./hpg-aligner build-sa-index -g Homo_sapiens.GRCh37.70.dna.chromosome.20.fa 0 -i index-chr20/

You should have an output like this:

Inside the _index-chr20_ folder you should have the follow files:

    ls -l chr20-index
    dna_compression.bin
    Homo_sapiens.GRCh37.70.dna.chromosome.20.fa.A
    Homo_sapiens.GRCh37.70.dna.chromosome.20.fa.CHROM
    Homo_sapiens.GRCh37.70.dna.chromosome.20.fa.IA
    Homo_sapiens.GRCh37.70.dna.chromosome.20.fa.JA
    Homo_sapiens.GRCh37.70.dna.chromosome.20.fa.S
    Homo_sapiens.GRCh37.70.dna.chromosome.20.fa.SA
    index
    params.info
    params.txt

#### DNA Aligning

#### RNA-seq Aligning