Telescope takes as input a gene model representing transposable element transcripts and an alignment of reads to the reference genome.

The gene model must be represented as a `GTF` file.

The alignment of reads to the genome is in either `SAM` or `BAM` format and **not coordinate sorted.**
This is because all possible alignments for a read should appear consecutively in the file. By default, `bowtie2` outputs in the order. If you have a coordinate sorted `BAM` you can sort by read name to get the correct order.

