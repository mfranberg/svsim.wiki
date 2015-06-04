#svsim simulate_genome

This page describes the svsim command for generating a reference genome.

The most simple way to run this command is 

```svsim simulate_genome path/to/outfile.fa```

This will generate a 1000bp genome in fasta format with one contig named '1' in ```path/to/outfile.fa```.
Each type of nucleotide (A,C,G,T) will have the same probability of beeing choosen for each position.
