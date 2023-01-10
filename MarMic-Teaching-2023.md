# ALIGNMENT AND TREES

In your home (or your preferred directory), create a directory to start playing around with trees :)

```
cd ~ #go to home directory
mkdir tree-tutorial #create directory for this tutorial
cd tree-tutorial #enter new directory
````
Copy the input directory with the selected sequences that we chose for you

```
cp -r /bioinf/courses/marmic-bioinf-intro/week1/tree-tutorial/input .
ls -R #check that directory with files were copied
```
You should see three fasta (`.fna`) files in the `input` directory: a set of RecA sequences, a set of SoxB sequences, and a set of 16S sequences. These were extracted from a set of MAGs of lucinid clam symbionts.
Now you are going to align these sequences, trying to keep your output organized:

```
mkdir output #create a directory for storing your outputs
mkdir output/align #create a directory inside the output directory to store your alignments

mafft --maxiterate 1000 --localpair --thread 4 input/soxb_extraction.fna > output/align/soxb_mafft_aligned.fa #align the SoxB sequences
mafft --maxiterate 1000 --localpair --thread 4 input/reca_extraction.fna > output/align/reca_mafft_aligned.fa #align the RecA sequences
mafft --maxiterate 1000 --localpair --thread 4 input/16s_extraction.fna > output/align/16s_mafft_aligned.fa #align the 16S rDNA sequences
```

Visualize your alignments in Aliview

```
aliview output/align/soxb_mafft_aligned.fa output/align/reca_mafft_aligned.fa output/align/16s_mafft_aligned.fa
```
Let's discuss:
* How do the different alignments look? Try to describe them.
* How do the alignments differ? What do you think is the biological explanation behind the differences?
* Which alignment do you think will produce a better tree and why?  

