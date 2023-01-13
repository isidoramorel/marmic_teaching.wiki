# ALIGNMENT AND TREES

## 1. Get the data 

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

## 2. Align the sequences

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
* How do the alignments differ? What could be the biological mechanism behind the differences?*
* Which alignment do you think will produce a better tree and why?  *

## 3. Infer and visualize the trees

It is time to infer the trees :) We are going to infer a maximum likelihood tree for each one of the alignments you just obtained. 

```
mkdir output/iqtree

#try to write a loop instead of using these commands:
iqtree -s output/align/soxb_mafft_aligned.fa -m MFP -bb 1000 -nt 4
iqtree -s output/align/reca_mafft_aligned.fa -m MFP -bb 1000 -nt 4
iqtree -s output/align/16s_mafft_aligned.fa -m MFP -bb 1000 -nt 4

mv output/align/*fa.* output/iqtree #move the iqtree output to iqtree directory
```
Now let's take a look at the output! First, go to the directory where we moved all the iqtree output, and look which files you got:

```
cd output/iqtree
ls
```

You should have 10 files for each alignment (30 files in total). (How do you count how many files you have for each alignment?)

* Chose one of the three gene trees (16s, soxb or reca):
  * Skim through the `.treefile` and `.iqtree`  files (use `cat` , `nano` , `less` , etc) 
    * What can you find in each file? Tip: take a look at the [iqtree manual](http://www.iqtree.org/doc/Tutorial)
    * What is Newick format?
    * Which substitution model did iqtree choose for the alignment you chose? A little tip [here](http://www.iqtree.org/doc/Substitution-Models)

Now for the moment of truth: 
1. Go to [iTol](https://itol.embl.de/)
2. Create an account
3. Go to My Trees

<img width="801" alt="image" src="https://user-images.githubusercontent.com/57356919/211574330-a149ac4b-9cec-431e-9758-4a45c50c0a38.png">

4. Upload your `.trefile`s (Tree Upload > Select files to upload)

<img width="445" alt="image" src="https://user-images.githubusercontent.com/57356919/211574971-adc66d06-7485-4957-97e1-0fbe461ecf9c.png">

5. Open one of the trees by clicking on the name

<img width="1350" alt="image" src="https://user-images.githubusercontent.com/57356919/211575292-c97f8ef5-e474-4447-a569-5b04be655b6f.png">

6a. Look at the unrooted tree by selecting Unrooted in Control panel > Mode

<img width="423" alt="image" src="https://user-images.githubusercontent.com/57356919/211578102-b7df3588-f0a9-4aa0-9631-d4f365ca869b.png">

6b. Go back to Rectangular Mode and root your tree (the outgroup is _Allochromatium vinosum_) by clicking on the branch > Tree structure > Re-root

<img width="433" alt="image" src="https://user-images.githubusercontent.com/57356919/211577275-119a6540-61c8-44df-9931-2cd0919c0bc6.png">

7. Display the bootstrap values in the Control Panel > Advanced > Bootstraps/ metadata > Display 

<img width="440" alt="image" src="https://user-images.githubusercontent.com/57356919/211578981-79dfe6f5-92af-45cb-adb4-38701468cb70.png">

8. Compare the Bootstrap values of the three trees. 
   - What is striking? 
   - Which gene tree has more resolution?
   - Does this correlate to what we observed in the alignments? 

9. Lets play around a bit in [iTol](https://itol.embl.de/help.cgi#annot) and make pretty trees :) 


# SCRIPTING AND LOOPS

## Exercises and respective solutions

### Ex1
Write a script: 
* create two text files 
  * write your name into the first text file 
  * print the current date in the second file and write a little message to your future self :)

```
#! /bin/bash

#create new file with touch
touch name.txt

#print your name and redirect output to name.txt
echo "Isidora" > name.txt

#create new file with touch
touch message_date.txt

#print current date with echo and redirect output to message_date.txt
echo "Written on 11.01.23 at 16:14" > message_date.txt

#create variable with date command
print_date=$(date)

#print variable with echo and redirect output to message_date.txt
echo "Read on $print_date" >> message_date.txt

#print your message with echo and redirect output to message_date.txt
echo "Hola Isi from the future" >> message_date.txt

#create a directory in your home and move the new files
mkdir ~/ex1
mv message_date.txt ~/ex1
mv name.txt ~/ex1
```


