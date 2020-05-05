# Glossary
* **Basecalling**
	* The process of translating a electrical signals(from fx MinION) to DNA sequences
* **De Novo Assembly**
	* DNA Sequencing _without_ a reference genome.
* **bp**
	* Base Pair, e.g. AT / TA or GC / CG
* **Short-read sequencing**
	* Older method, reads only short sequences (hundredths) at a time, resulting in making assembly much harder, because there is less overlapping data
* **Long-read sequencing / Third generation**
	* Newer method, reads > 20k at a time
* **Contig**
	* From contiguous; an overlapping set of DNA-sequences that together represent a consensus DNA region.
* **Scaffolds**
	* ::MISSING::
* **Repeats** / **Homopolymers**
	* The (many) identical sections contained in DNA sequences. (Actual, not predicted). Often thousands of nucleotides in length.
* **Nucleotide**
	* Molecule that is the building block of DNA and RNA; contains a (nucleo)base (e.g. ATGC), five-carbon sugar, and a phosphate group. 
* **k-mer**
	* The result of sliding a window of size k over a sequence with step size 1 and storing all the results.
		* `k_mer(“ATGGC”, k=2) => [“AT”, “TG”, “GG”, “GC”]`
* **Assembly**
	* The process of combining reads using overlapping sections into an entire genome.
	* Depends on the quality of each read and the depth of the analysis.
* **Depth**
	* The number of copies used in a single analysis
* **GC** / **% GC** / **GC-Content**
	* The amount of guanin / cytosin in an organism. High GC organism are hard to read and assemble. (src: https://www.melbournebioinformatics.org.au/tutorials/tutorials/assembly/assembly-protocol/) 
* **Read Accuracy**
	* How well does the basecalled sequence match the actual sequence? Typical results: 60-92%
* **Taxon-specific**
	* Specific to some taxonomy at an arbitrary level: one species(humans), one family of species (e.g. all coli), one class (e.g. mammals).
* **Taxa**
	* Plural of taxon
* **Raw signal basecaller**
	* Raw Signal -> DNA Sequence. As opposed to an event basecaller.
* **Event basecaller**
	* A Basecaller that uses events as input instead of the raw signal.
* **Event**
	* Ideally, events represent when a context has shifted by one base. Algorithms for determining this is, however, not perfect.
	* The event is summarised by the mean and variance of the current and by the event duration.
* **Context**
	* When DNA moves through a nanopore, five to six bases are read at a time. This is the context.
* **CTC**
* **QC**
* **Logits**
	* The activation right before the final normalization (softmax) layer
* **Chunking**
* **BLEU** (some metric)
* **Greedy Decoder**
	* Transforms the output of the basecalling model into a sequence of bases. It simply uses argmax for each position in the sequence (the model outputs a probability for each base in each position).
* **Beam Search**
	* [An intuitive explanation of Beam Search - Towards Data Science](https://towardsdatascience.com/an-intuitive-explanation-of-beam-search-9b1d744e7a0f)
* **Long Short Term Memory (LSTM)**
* **Bidirectional LSTM (BRNN)**
	* Uses two LSTM networks, one using the in-order input sequence, the other using the reversed input sequence, thereby allowing the network to look in the past and future for related information.
	* Is memory intensive.
	* [How to Develop a Bidirectional LSTM For Sequence Classification in Python with Keras](https://machinelearningmastery.com/develop-bidirectional-lstm-sequence-classification-python-keras/)
* **Gated Recurrent Unit (GRU)**
* **Reverse GRU**
* **RGRGR**
	* Alternating reverse-GRU and GRU layers used in Albacore, Guppy, and Scrappie.
* **Methylation Motifs**
	* Assumes to be sequences of specific patterns in the DNA. Perhaps the same as Dcm-methylation sites.
* **Dcm-methylation sites**
	* A motif of the form CCAGG or CCTGG
* **Nanopolish**
	* A way to post-process the output using the raw signal. Can be run multiple times for increased results.
* **PCR-amplified**
	* “Polymerase chain reaction” is a technique to rapidly produce millions to billions of copies of a single piece of DNA. Usually just a small part of the DNA / a subsequence.
* **Metagenomics**
	* The study of genetic material collected directly from environmental samples. As compared to samples produced in a lab.
* **Pathogen**
	* Bacteria, virus, or other microorganisms that can cause illnesses.
* **Transducer** (added to basecaller)
	* https://doi.org/10.1038/nbt.4060
	* Helps with homopolymer calls.
* **FlipFlop**
	* Use casing (A vs a) instead of dashes/empty to determine when a new base has been read. (Related to how CTC works, where it might produce multiple outputs for one entity—so how do we collapse them into one entity, and what happens when two or more of the same entity are next to each other.)
* **Qscore / Phred quality scores**
	* Accuracy on a logarithmic scale where Q10 = 90%, Q20 = 99&, Q30 = 99,9%
* **SNPs / Single Nucleotide Polymorphisms**
	* DNA base substitutions/mutations, which are identified from comparing the whole genome sequence with the known structure. Used to find dangerous mutations related to foodborne and other types of diseases.
* **Adapter**
* **Barcode**
	* Additional “identifier” DNA attaches chemically to the beginning and end of some DNA so that it can easily be identified later.
* **Indel Region**
* **Sliding Window**
* **Chunk**
	* _Assumed_ to be part of a complete signal from an ONT device. Examples of 4000 signal values in a chunk has been seen.
* **Sloika**
	* A tool by ONT where you can try different models using Guppy.
	* [GitHub - nanoporetech/sloika: Sloika is Oxford Nanopore Technologies’ software for training neural network models for base calling](https://github.com/nanoporetech/sloika)
* **Flowcell**
	* Part of the MinION device.
* **Plasmid**
	* A genetic structure in a cell that can replicate independently of the chromosomes
* **Demultiplexed**
	* Related to reads, can be improper
* **BLAST Identity**
	* A specific algorithm for calculating the identity score
	* [On the definition of sequence identity](https://lh3.github.io/2018/11/25/on-the-definition-of-sequence-identity)
* **Rebaler**
	* A tool for generating consensus sequences. Built to compare basecallers. 
	* [GitHub - rrwick/Rebaler: reference-based long read assemblies of bacterial genomes](https://github.com/rrwick/Rebaler)
* **NUCmer**
	* Tool for comparing large DNA Sequences
	* [Versatile and open software for comparing large genomes | Genome Biology | Full Text](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2004-5-2-r12)
* **HMM / Hidden Markov Model**
* **POA**
* **Single-Stranded DNA**

## File Formats
* **FAST5**
	* The binary fileformat used in HDF5.
* **FASTA**
	* Text-based fileformat for representing either nucleotide or amino acid sequences
* **FASTQ**
	* Similar to FASTA, but also contains Quality Scores. The quality score is represented using a single ASCII letter using their int value as a measure of quality (higher = better)
		* Lowest to highest:
			*   !”#$%&’(’*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^`abcdefghijklmnopqrstuvwxyz{|}~
* **BAM** / **SAM**
	* Other file formats for storing sequence data, B is the binary version
* **HDF5**
	* A commonly used file format for storing large amounts of data while enabling easy sharing and other benefits.
	* Structure: (for our data)
		* Reads
			* ‘00001adf-3ecc-49c3-824f-68f88e475ddf’
				* Dacs
					* `dacs[:10] == array([570, 530, 470, 465, 450, 453, 454, 448, 461, 458], dtype=int16)`
				* Ref_to_signal
					* `ref2sig[:10] == array([307, 319, 323, 331, 355, 359, 371, 395, 399, 423], dtype=int32)`
				* Reference
					* `ref[:10] == array([2, 3, 2, 0, 0, 1, 3, 2, 3, 2], dtype=int16)`
			* ‘00003587-d7a4-4f1a-a5d5-a69afb4a2216’
				* Similar to above ^
	* [taiyaki/FILE_FORMATS.md at 41fcefb7f194e12060af438dfceed86c9cca06e7 · nanoporetech/taiyaki · GitHub](https://github.com/nanoporetech/taiyaki/blob/41fcefb7f194e12060af438dfceed86c9cca06e7/docs/FILE_FORMATS.md)
* **H5PY**
	* A python library that works with the HDF5 format.

## Devices
* **Illumina HiSeq 2000**
	* Very accurate device for DNA Sequencin