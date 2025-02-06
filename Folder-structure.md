## Pipeline Result Folder Structure

The result folder name is dynamically updated based on the input folder name and analysis steps. It includes information about the chosen `--length_to_extract` parameter (after the initial TRS step) and the chosen `--threshold` for `cd-hit` (after clustering is complete).

### TRS_output
Contains four files:
1. `*_results.csv` – Raw results of TRS analysis, containing information about all sequences flanked by trinucleotide repeats, including the class to which the repeat belongs.
2. `Interiors.txt` – Temporary file storing results of the currently analyzed FASTA file, overwritten when progressing to another file.
3. `combined_sequences.fasta` – Contains short sequences (dependent on `--length_to_extract` argument) flanked by left and right trinucleotide repeats. The sequence direction is denoted by `L/R`, and the TRS class by a number (1-60).
4. `combined_sequences_unique.fasta` – Similar to `combined_sequences.fasta` but includes a unique identifier corresponding to the row where the sequence is found in `*_results.csv`.

### cd-hit_results
Contains two files and a folder:
1. `combined_sequences_unique_cdhit.clstr` – `cd-hit` generated clustering result.
2. `combined_sequences_unique_cdhit` – Contains all sequences found in clusters with more than one member.
3. `fasta_clusters/` – Folder containing clustering results for clusters of all sizes, including separate subfolders for clusters of a given size.

### filtered_sequences
Contains one file:
1. `not_in_clusters_combined_sequences_unique.fasta` – Contains sequences that belong to clusters with only one member (equivalent to `cluster_size_1`).

### intermediate_sequences
Contains one file:
1. `full_sequences.fasta` – Full sequences created from flanking sequences that were found to be unique.

### final_results
Contains one file:
1. `full_sequences_final.fasta` – Full sequences that were found to be unique after all processing steps.