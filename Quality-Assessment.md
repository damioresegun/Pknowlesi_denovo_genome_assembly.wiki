#### QUAST
- Quast is carried out at several point of the pipeline after *de novo* assembly. 
- Quast is only configured at the moment for the normal Quast pipeline. However, the script will soon be updated for Quast-LG.
- Until this occurs, I would suggest manually carrying out Quast-LG yourself after completion
- Quast is called from the `Quast.sh` script to assess the quality of the clean assembly, medake corrected, pilon polished and masked assemblies
- Outputs are placed in the `Quast_Output` directory for each step assessed
#### BUSCO
- BUSCO is implemented in this pipeline using a docker image and is used to assess the completeness of the assemblies at different stages of the pipeline
- There is might be some issue in running the docker image however the documentation from the BUSCO bitbucket website should be helpful in sorting it out.
- If unsuccessful, get in contact
#### Pomoxis
- Pomoxis is running using different functions within the `pomoxis_analyse.sh` script
- It is called to provide extensive metrics for the assemblies at several points of the analysis. 
#### Assembly-stats
- Throughout the pipeline, assembly-stats is used to carry out simple assembly metrics calculations of reads, assemblies and finally draft genomes. 