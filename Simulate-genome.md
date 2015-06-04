#svsim simulate_genome

This page describes the svsim command for generating a reference genome.

The most simple way to run this command is 

```svsim simulate_genome path/to/outfile.fa```

This will generate a 1000bp genome in fasta format with one contig named '1' in ```path/to/outfile.fa```.
Each type of nucleotide (A,C,G,T) will have the same probability of beeing choosen for each position.
The first line of the fasta file describes the name of the contig and name of genome and looks like:  

\>1|dna:chromosome|chromosome:normal-genome:1:1:1000:1|REF  

## Controlling distribution of nucleotides

The distribution of the nucleotides can be controlled with the flag ```-p/--probabilities```.
This flag takes four floats and the sum must equal to 1.  
**Example:**  
```svsim simulate_genome path/to/outfile.fa -p 0.2 0.1 0.5 0.2```

## Simulating multiple contigs

There are two ways to simulate multiple contigs, from the command line or from a tab separated file.

### Command line
On the command line one gives the name of the contigs with flag ```-c/--contig``` and the length of the contigs with flag ```-l/--contig_length```.  
**Example**  
```svsim simulate_genome examples/test.fa -c 1 -c 2 -l 1000 -l 500```  
Will generate a genome with contigs '1' and '2' of lengths 1000 and 500.

### File
Create a tab separated file with ```contig_name    contig_length``` like:  
```
$cat contigs.tsv
1    1000
2    500
3    2000
```
and run  
```svsim simulate_genome examples/test.fa --contig_file contigs.tsv```

