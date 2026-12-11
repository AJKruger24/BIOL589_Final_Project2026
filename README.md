# Taurine related genes in *Mytilus californianus*. 

This is a README for my BIOL589/FinalProject Script I have developed for this class. It has code needed to rewrite fasta files and BLASTP agaisnt your own reference database. 

### Purpose
This code is to transform a preexisting transctiptome file into a new FASTA that can then be blasted for genes of interest. This script should be relatively interchangeable with any files, with the intent of rewriting a file with only relevant information. The files used in my code have not been attached as they are very large and could not be uploaded to GitHub. 

### Setup
To run this script, you need to make sure to install a conda environment becuase it is a Python script. Once loaded, it is important to also import the csv modules into the current environment you're working in to use the csv reader and writer commands. 

``` module load blast_wise
with open ("final_annotated_short.txt") as file, open ("query_peptide.fa", "w") as fileout:
    reader = list(csv.DictReader(file, delimiter="\t"))
    writer = csv.writer(fileout, delimiter="\t")
    writer.writerow(["gene_id", "transcript_id", "peptide"])
    for line in reader:
        query_lines = line["#gene_id"], line["transcript_id"], line["peptide"]
        #print(query_lines)
        writer.writerow(query_lines)
```

### Input
The input file I used was a transcriptome file in txt format and I parsd out the columns needed for my output. The script should be interchangeable with any file type that is tab delimited or in csv format. 

### Usage
The best thing I can reccomend for this script is to run a dummy file while you are troubleshooting. My original input file was 804Mb and it made it impossible to print any lines to screen without crashing my kernal. I made a "short" file that only had the forst 10 lines of my original, and used that to work my way through my code. I then went back and re ran it all with my actual input and putput files and was able to get it to work. 

### Output
The final output for this code should be a smaller file that contains only the data needed. In my case, it has the three columns of data that I needed, which I cna know use in BLAST much easier. It helpd reduce the noise of extra data and make it smaller and easier to store. I wrote my outputs as FASTA files, but any format would work depending on the goal. 

Tips: Make sure to be mindful of the csv reader and writer! It is helpful but can be tricky if not set up properly. 

