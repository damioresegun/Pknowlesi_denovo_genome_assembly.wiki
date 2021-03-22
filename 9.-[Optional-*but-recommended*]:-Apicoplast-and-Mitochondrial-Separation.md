#### Remove API and MIT
- Place polished assemblies into a directory and provide the full path to the directory 
- Separate the chromosomes of the reference genome to get the reference apicoplast and mitochondrial sequence
  - First separate the chromosomes with csplit
  `csplit -f chr -s -z reference.fasta '/>/' '{*}'`
  - Rename the separated chromosomes
  ```bash
  for i in chr*;
  do
  head -n 1 ${i}
  n=$(sed 's/>// ; s/ .*// ; 1q' "$i") ;
  #mv ${i} "${i}_{${n}}.fa" ;
  mv ${i} "${n}.fa" ;
  done
  ```
- Open the `API_MIT_removal.sh` script, add the necessary variable options and run the script
- Apicoplast and Mitochondrial contigs will be saved in `/your/save/directory/API_MIT/ExtractedContigs`
- The apicoplast and mitochondrial genome free *de novo* assemblies are saved in `/your/save/directory/API_MIT/API_MIT_Free`
#### Circularisation and Completion
- The pipeline does not support this however, you have options. 
- [Circlator](https://github.com/bretonics/circlator) is a good place to start to circularise the genome
- [Prokka](https://anaconda.org/bioconda/prokka) may also be appropriate to annotate your circularised apicoplast and mitochondrial genome
- [BRIG](https://github.com/happykhan/BRIG) can then be used for visualisation and comparisons between isolates