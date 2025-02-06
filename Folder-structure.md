The result folder name is chosen set based on the name of the input folder and gets dynamically updated according to analysis steps and includes information about chose –length_to_extract parameter (after initial TRS step is done) and bout the chosen –threshold for cd_hit (added after clustering is complete) 
    • TRS_output – contains four files:
        1. *_results.csv – raw results of TRS analysis contains information about all sequences flanked by trinucleotide repeats including to which class this repeat belongs to. 
        2. Interiors.txt – temporary file that stores the results of currently analyzed FASTA file, get’s overwritten each time the analysis progresses to another file
        3. combined_sequences.fasta – contains short sequences( dependant on –length_to_extract argument) flanked by left and right (sequence direction is denoted by L/R and the class of TRS by a number 1-60) ended trinucleotide repeats  
        4. combined_sequences_unique.fasta – contains the same data the combined_sequences.fasta does with addition of the unique identifier corresponding to the row sequence can be found in in *_results.csv file
      
    • cd-hit_results – contains two files and a folder:
        1. combined_sequences_unique_cdhit.clstr – contains cd-hit genereated clustering result
        2. combined_sequences_unique_cdhit – contains all sequences that were found in clusters with more than 1 member
        3. fasta_clusters folder – contains the clustering results for clusters of all sizes as well as breakdown of clusters of a given size (separate folders).
           
    • filtered_sequences – one file:
    1. not_in_clusters_combined_sequences_unique.fasta – content is the same as in cluster_size_1 so all sequences belonging to clusters with only one member

    • intermediate_sequences – one file :
    1. full_sequences.fasta – full sequences created from flanking sequences that passed were found to be unique
      
    • final_results – one file:
    1. full_sequences_final.fasta – full sequences that were found to be unique

              
