# ALIGNMENT AND TREES

In your home (or your preferred directory), create a directory to start playing around with trees :)

```
cd ~
mkdir trees
cd trees
````
Copy the input directory with the selected sequences that we chose for you

```
cp -r /bioinf/courses/marmic-bioinf-intro/week1/trees/input .
ls -R
```
You should find a set of RecA genes and a set of SoxB genes. These were extracted from a set of MAGs of lucinid clam symbionts.
Now you are going to align these genes

```
mkdir output
mkdir output/align
mafft --maxiterate 1000 --localpair --thread 4 input/soxb_extraction.fna > output/align/soxb_mafft_aligned.fa
mafft --maxiterate 1000 --localpair --thread 4 input/reca_extraction.fna > output/align/reca_mafft_aligned.fa

```

Visualize your alignment in Aliview

```
aliview output/align/soxb_mafft_aligned.fa output/align/reca_mafft_aligned.fa
```
Let's discuss:
How do the alignments look? 
