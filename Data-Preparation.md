### Data Preparation
This section mainly covers initial parsing, basecalling, demultiplexing and adapter removal from the raw Nanopore reads. 
- First confirm if the data you wish to process has been previously basecalled.
  - This allows you to re-try the entire analysis without undertaking the basecalling step
### Basecalling
- This pipeline is tuned for Guppy GPU basecalling. While it is possible to carry out Guppy basecalling on a CPU, I would advise not to attempt this with a Plasmodium whole genome as it is quite simply too slow.
- If you update your Guppy version between analyses, I would suggest re-running this pipeline to ensure you obtain the best results.
- `${SCPTS}/Basecalling.sh $RPATH $DPATH $FLOWCELL $KIT $ONT`
  - Calls the Basecalling script in the provided path to where the package scripts are stored. 
  - Uses `RPATH` as the input of the raw reads; `DPATH` as the output of the basecalling
  - Outputs will be saved in the directory called `Basecalling` within the experiment name you have provided 
### Demultiplexing
- While guppy also contains a demultiplexer, qcat was found to be better at correct binning of barcodes
- However, qcat is now deprecated and **Oxford Nanopore now recommends the use of the guppy demultiplexer rather than qcat**
- The general set up for the Guppy basecaller (*guppy_barcoder*) is present in the `Demultiplexing.sh`. It can be run by uncommenting the section and changing `KIT2` to `KIT` on the `${SCPTS}/Demultiplexing.sh $DPATH $DEMULP $THREADS $KIT2 $ONT 2>&1 | tee $LOGFF/Demultiplexing/${EXPMT}.txt` command
### Adapter Removal
- Porechop is used here to remove adapters attached to each read. 
- Input are the gzipped fastq outputs of demultiplexing
- Outputs gzipped barcode fastq files of adapter free binned barcodes
- Assembly metrics are checked using assembly-stats and saved in `Stats` directory
### Checks
- At this point, the script carries out some preliminary checks before proceeding to the the alignment stage
- Firstly, check are done to see if isolates in the current run have been previously analysed
- To do this, the script checks in the `"IsolatesToAlign"` directory for the same isolate ID. If found, the previous version of the isolate is moved to the `"Duplicate_Isolates_AdapterRemoved"` with the date and time appended to the file name. 
- If not previously run, the script proceeds to the alignment step