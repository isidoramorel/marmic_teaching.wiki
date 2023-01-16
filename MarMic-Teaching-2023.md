# SCRIPTING AND LOOPS

## Exercises and respective solutions

### Exercise 1:     
Writing a bash script:     
Write a bash script that allows you to create a new directory in your home folder. Inside that directory, there should be two text files. One text file contains your name and in the other text file, there is a little message you write about our lives today to be read by a person in 200 years from now. Also in the second text file, you have to add date and time manually. Furthermore, you add a command that will print the date and time every time when somebody runs the bash script.     

```
#!/bin/bash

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

### Exercise 2.1

Create a folder and pull all the sequences with a specific prefix in their name into that folder. 

```
mkdir R1_001
for f in *_R1_001.fa; do mv $f R1_001; done
```

### Exercise 2.2

Count the headers in each file.    

```
for f in *_R1_001.fa; do grep -c ">" $f; done
```

### Exercise 2.3

Create directories for R1 and R2 and move the R1 file to R1 directory and R2 files to R2 directory.

```
for r in R1 R2; 
do mkdir $r
mv *${r}_001.fa $r; 
done
```

### Exercise 3.1    

In the folder /bioinf/courses/marmic-bioinf-intro/week1/Illumina_raw you can find the following Illumina sequencing raw reads:
<img width="1044" alt="image" src="https://user-images.githubusercontent.com/95874560/212557966-08a13e04-c571-4585-bc58-ec6a887ceb86.png">

To make following work with these files easier, we would like to rename them. Since we are a bit lazy and doing that manually at some point with >50 files is just a big pain, we'd love to use a loop here. 

1. Please copy all files into a new folder ( `mkdir`) in your home directory. 

--- insert explanation of raw read names ---

2. Relevant information of the name are the library and the R1/ R2. 
3. Please rename the reads in a way that we have the library name and the read direction in the filename. 

```
libs=$(echo 5278_B 5278_E 5278_L 5278_U)

for i in libs; do ${i}*_R1_001.fastq.gz ${i}_R1.fastq.gz; done
for i in libs; do ${i}*_R2_001.fastq.gz ${i}_R2.fastq.gz; done
```

### Exercize 3.2

Now, we would like to add the current date to the filename to make it easier to remember, when we worked with them. 

```
libs=$(echo 5278_B 5278_E 5278_L 5278_U)
day=$(date +%F)

for i in $libs; do mv ${i}_R1.fastq.gz ${day}_${i}_R1.fastq.gz; done
for i in $libs; do mv ${i}_R2.fastq.gz ${day}_${i}_R2.fastq.gz; done
```


### Exercise 4

High performance computing servers (HPCs) often have very strict policies about data storage. For them, it is expensive to store and back up a lot of data. Computation is much cheaper these days than storage. It is recommended that you create a working directory for each job you are running. You will do all your calculations in that temporary directory, download the relevant results, and then delete all the rest. To enforce this practice, IT or server managers will delete all your files when they reach a specific age.
If you want to protect your data from getting old, you can apply the following life hack:
Touch all the files in your working directory to keep them young. Additionally, you need to recursively go into all the downstream directories too and touch all the files there as well.
Please write this life hack.
<br/>
First, just play with “find” to understand how it works:    

```
find interesting/directory/ -type f
```

-type f == file

- If you want to search in your current directory and all the directories underneath it, just type “.” for the first argument after find.  
- The output of the find command gives you all the files your command will be applied to.

Now run ls -l to see the “old” modification dates of all your files.

```
ls -l
```

Now use piping!    

```
find interesting/directory/ -type f | touch
```
```
find . -type f | touch
```

--> PIPING DOES NOT WORK WITH FIND COMMAND!    
There is a difference between standard input and command line.    
The files you list after touch (BTW; this would also apply to “rm”) are arguments and are made available through a special variable called argv internally. The standard input looks to stdin to find a file (standard input).    
Touch takes its arguments from the command line but ignores standard input. You can pipe anything to it you like; it’ll just throw that data away. That’s where xargs comes in handy. It reads lines on standard input and turns them into command-line arguments, so you can effectively pipe data to the command line of another program. It’s a neat trick.    

```
find . -type f | xargs touch
```

the most elegant solution:

```
find . -type f -exec touch {} +
```
OR
```
find . -type f -exec touch {} \
``` 
the "backslash" is to end the -exec command.
the "plus" indicates that find should group as many file names as convenient into a single command invocation    

check with ls -l if it worked.
```
ls -l
```

### Surplus exercise

```
for FILE in *.txt;
do mv ${FILE} ${DAY}-${FILE} ; 
done 
```

### SLURM Exercise 
```
#!/bin/bash
#
#SBATCH --job-name filtering
#SBATCH --partition=basic
#SBATCH --cpus-per-task=8
#SBATCH --mem=1000
#SBATCH --output=fastq_filtering-%j.out
#SBATCH --error=fastq_filtering-%j.err
#usage

module load bbmap/37.61

# filter fastq with bbduk - check for adapters and phiX contamination, trim sequences by q=15 and require at least 149 bases.
bbduk.sh -Xmx1g in1=${1%%.gz} in2=${2%%.gz} out1=${1}.adapterclean1.fastq out2=${2}.adapterclean2.fastq ref=/apps/bbmap/37.61/resources/adapters.fa ktrim=r k=21 mink=11 hdist=2 tpe tbo
```

### Advanced SLURM Exercise    
```
for f in *_R1_001.fastq.gz; do sbatch your_new_bash_script.sh $f ${f%*R1*}R2_001.fastq.gz; done
```

```
#!/bin/bash
#
#SBATCH --job-name filtering
#SBATCH --partition=basic
#SBATCH --cpus-per-task=8
#SBATCH --mem=1000
#SBATCH --output=fastq_filtering-%j.out
#SBATCH --error=fastq_filtering-%j.err
#usage
# for f in *_R1_001.fastq.gz; do sbatch /scratch/clamchatka/trans_isthmus/metagenomes/filter_working.sh $f ${f%*R1*}R2_001.fastq.gz; done

module load bbmap/37.61

# filter fastq with bbduk - check for adapters and phiX contamination, trim sequences by q=15 and require at least 149 bases.
bbduk.sh -Xmx1g in1=${1%%.gz} in2=${2%%.gz} out1=${1}.adapterclean1.fastq out2=${2}.adapterclean2.fastq ref=/apps/bbmap/37.61/resources/adapters.fa ktrim=r k=21 mink=11 hdist=2 tpe tbo
```

# Advanced BLAST exercise

```
#!/bin/bash
list=$(ls /bioinf/databases/ncbi/nr-20170215 | grep nr | cut -f1,2 -d'.' | uniq | head -n85) ; for each in $list; do blastp -db /bioinf/databases/ncbi/nr-20170215/${each} -query mysterious_and_translated.faa -max_target_seqs 6 -max_hsps 1 -num_threads 4; done >> mysterious_sequence_aa_out_v1.txt
```
Ideally, you run this in screen.    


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
