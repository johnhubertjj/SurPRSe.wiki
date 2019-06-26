# BEFORE YOU START any analysis

* Ensure your training set (GWAS summary stats) contains AT LEAST these columns: 
    * Chromosome number
    * Base-pair position
    * A1 reference allele
    * Either a BETA or OR column
    * A Standard error column 

* Ensure your genome build of both genotype and GWAS summary stats are the same


# How to debug your analysis on the Raven supercomputer

The entire pipeline runs predominantly from two scripts:  
```bash
/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/PRS_Pipeline_for_local.sh
/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/PRS_arguments_script.sh
```
But despite an effort to make the analysis run smoothly for multiple input datasets on the neurocluster, the pipeline is very much in the early stages and therefore:
* error catching steps have not been designed  
* A log of all output is directed into one very, very large file for interpretation after the analysis has finished.

In order to aid confusion, lets step through `PRS_Pipeline_for_local.sh`:

```bash
  1 #! /bin/bash
  2 
  3 #PBS -q serial
  4 #PBS -P PR54
  5 #PBS -l ncpus=16
  6 #PBS -l mem=40gb
  7 #PBS -l walltime=24:00:00
  8 #PBS -o /home/c1020109/Summary_stats_info_Biobank_PRS
  9 
```
Need to change to output to the user's home directory...

`#! /bin/bash` is your interpreter and is essentially our "translator" for the server. it will recognise that our current script is a **b**ourne **a**gain **sh**ell script

`#PBS` is another interpreter, but this time for the queuing system on the Raven supercomputer, please replace with your relevant user information

For example based on the above:

* `-q serial` is the queue to use on the raven supercomputer. Since the pipeline splits the analysis into chromosomes for the majority of the run-time, one node ("Imagine it being like a Pseudo-desktop computer") is all that is required.

* `-P PR54` is your project name on raven. If you don't have a project, please consult ARCCA at ARCCA-Help@cardiff.ac.uk or the HPC team at ipmcn-cngg-hpc@cardiff.ac.uk.

* `-l ncpus=16` is the number of cores required for the analysis on the compute node. 

    * Essentially even your desktop computer will have a number of processors to split up any "jobs the computer is required to do" eg: if we were to run 12 scripts, we could cut down the run-time by a factor of 12 by sending those 12 scripts to run on 12 processors simultaneously.
 
    * Usually only 12 cores are available on serial, but it's always nice to be optimistic in situations where your job is to argue with a computer.

* `-l mem=40gb` is the memory required to run your analysis.

    * Usually this is a vague estimate depending on the size of your input training and testing sizes. For most cases, (around 30-40,000 individuals) 40gb should be enough memory to run the analysis. If it isn't, increase the memory or move to a queue with more memory allowance. (maximum on serial is 46gb)

* `-l walltime=24:00:00` the length of time allowed until your job will be automatically be "killed". This prevents scary emails from computer scientists.

* `-o /home/c1020109/Summary_stats_info_Biobank_PRS` replace with a path to where you want a  blank log file to be stored. Why does this exist you ask? because in normal circumstances your job on raven will output to this file, but since we are running multiple "jobs" in parallel within the pipeline, I've redirected all output to one file to ensure sanity is kept to a maximum...although this is really a glass half empty or glass half full type of situation...



```bash
 13 whereami=$(uname -n)
 14 echo "$whereami"
 15 
 16 if [ "$whereami" = "v1711-0ab8c3db.mobile.cf.ac.uk" ]; then
 17 home_OS="/Users"
 18 extra_path="/johnhubert/Documents/PhD_scripts"
 19 system=MAC
 20 
 21 elif [ "$whereami" = "johnhubert-ThinkPad-P50" ]; then
 22 home_OS="/home"
 23 extra_path="/johnhubert/Documents"
 24 system=LINUX 
 25 
 26 elif [[ "$whereami" = *"raven"* ]]; then
 27 home_OS=${HOME}
 28 
 29 # extra_path must be NULL or a path
 30 extra_path=NULL
 31 system=LINUX
 32 fi

```
This confirms where the analysis is taking place and what Operating system it is running on. For our purposes, Raven is built on UNIX so only one change might be necessary.

The extra path argument exists in case you are not able to store this workflow on your home directory on raven (`/home/$USER/`). If you have created a subdirectory before cloning this repository (eg `/home/$USER/Polygenic_pipeline`) then assign `extra_path="/Polygenic_pipeline"`. If however, you have just cloned the directory into your home directory, leave this argument as `extra_path=NULL`

```bash
34 if [[ "${extra_path}" != "NULL" ]]; then
 35 path_to_scripts="${home_OS}${extra_path}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/"
 36 path_to_pathway_scripts="${home_OS}${extra_path}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Pathway_analysis_scripts/"
 37 path_to_gene_scripts="${home_OS}${extra_path}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Gene_analysis_scripts/"
 38 
 39 else
 40 path_to_scripts="${home_OS}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/"
 41 path_to_pathway_scripts="${home_OS}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Pathway_analysis_scripts/"
 42 path_to_gene_scripts="${home_OS}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Gene_analysis_scripts/"
 43 fi
```
This bit of flow control (if-else statements) builds our initial 'trunk' for the 'branches' of scripts that are going to continually referenced throughout the pipeline. Depending on what you stated for the `${extra_path}` variable, the workflow will adjust accordingly.

The `path_to_scripts` argument references our backbone directory where all our scripts for producing a whole genome polygenic risk score are kept. If an error occurs while running **ONLY** a whole genome polygenic risk score, the script responsible is likely to be within this directory

Both `path_to_pathway_scripts` and `path_to_gene_scripts` are under active development, but if you are feeling adventurous, the "pathway" polygenic risk score workflow is fully functional (tutorial coming soon).

```bash
 46 source ${path_to_scripts}Pipeline_Preparation.sh
```

This reads into memory our "config" file where most (soon all) editing of these scripts should take place. This allows the workflow to be reproducible with different input datasets, and also produce consistent polygenic risk scores across different significance thresholds and QC thresholds. 

**FYI**: By now you should also note that the creation of a variable (eg `variable_name=1`) **DOES NOT** require `${}` notation but after saving the variable to memory, you should refer to it as: `${variable_name}` whenever possible.  

```bash
 48 log_file_name="${validation_set_name}_${training_set_name}_PRS_analysis"
 49  exec &> "${log_file_name}"_logfile.txt 
```

the lines `${log_file_name}` and `exec` will redirect all future output into a new log file in our current working directory as stated in [Example prs tutorial](Example prs tutorial)

```bash
52 source ${path_to_scripts}Plink_arguments_files_R_scripts.sh
```
 
The above script produces a significance threshold input file in the same format that is seen in [plink 1.9's --q-score-range argument](https://www.cog-genomics.org/plink/1.9/score)

```bash
55 source ${path_to_scripts}Summary_stats_to_chromosome_converter.sh
```

I have called another shell script to run QC on the training data for the polygenic risk score. Look within `Summary_stats_to_chromosome_converter.sh` to see which scripts QC the summary statistics.  

```bash
 59 if [[ "${Using_raven}" = "FALSE" ]]; then
 60 
 61 # Quick fix for permissions on local and on the cluster
 62 sudo parallel ${path_to_scripts}POLYGENIC_RISK_SCORE_ANALYSIS_CLOZUK_PRS_JOB_ARRAY.sh ::: ${Chromosomes_to_analyse[@]} ::: ${Director    y_to_work_from} ::: ${path_to_scripts} ::: ${system} ::: ${training_set_name} ::: ${validation_set_name}
 63 else
 64 # For use on local
 65 parallel ${path_to_scripts}POLYGENIC_RISK_SCORE_ANALYSIS_CLOZUK_PRS_JOB_ARRAY.sh ::: ${Chromosomes_to_analyse[@]} ::: ${Directory_to_    work_from} ::: ${path_to_scripts} ::: ${system} ::: ${training_set_name} ::: ${validation_set_name}
 66 fi
``` 
This is where it gets slightly tricky. The final feature of this workflow is the use of the parallel command. Essentially, because we split up all our datasets into chromosomes (up to 22), we need a way to pass the same instructions 22 times. The parallel command works by having the script as the first argument, and then every argument followed by a `:::` will be split across 22 versions of the same script on a different processor on raven.  

This is useful if we have an argument that is not the same value, for example `${Chromosomes_to_analyse[@]}` calls out an array of 1-22 if you assigned ``Chromosomomes_to_analyse=(`seq 1 22`)`` in `PRS_arguments_script.sh` . Therefore, for each of the 22 scripts that are run will get a different number referring to the chromosome that `POLYGENIC_RISK_SCORE_ANALYSIS_CLOZUK_PRS_JOB_ARRAY.sh` will analyse.

```bash
08 if [ "${Extra_analyses}" = "TRUE" ]; then
109         echo hi
110 length_of_extra_analysis_array=`echo ${#Name_of_extra_analysis[@]}`
111         if [ "${length_of_extra_analysis_array}" -eq  "2" ]; then
112                 echo hi all
113                 Name_of_extra_analysis_specific=(Pathways Genes)
114                 ${path_to_gene_scripts}Gene_analysis.sh ${Directory_to_work_from} ${path_to_scripts} ${system} ${path_to_gene_scripts} ${Name_of_extra_analysis_specific[1]}
115                 ${path_to_pathway_scripts}Pathway_analysis.sh ${Directory_to_work_from} ${path_to_scripts} ${system} ${path_to_pathway_scripts} ${path_to_gene_scripts} ${Name_of_extra_analysis_specific[0]}
116 
117         elif  [[ "${Name_of_extra_analysis[0]}" = "Pathways" ]]; then
118                 echo hi Pat
119                 echo ${Name_of_extra_analysis[0]}
120                 ${path_to_pathway_scripts}Pathway_analysis.sh ${Directory_to_work_from} ${path_to_scripts} ${system} ${path_to_pathway_scripts} ${Name_of_extra_analysis[0]}
121 
122         elif [[ "${Name_of_extra_analysis[1]}" = "Genes" ]]; then
123                 echo hi Gene
124                  ${path_to_gene_scripts}Gene_analysis.sh ${Directory_to_work_from} ${path_to_scripts} ${system} ${path_to_gene_scripts} ${Name_of_extra_analysis[1]}
125         fi
126 else
127         # Need an alternative to Raven's log files to extract locally on the computer probably output important information to one file
128         ${path_to_scripts}PRS_ANALYSIS_SERIAL_no_set.sh ${Directory_to_work_from} ${path_to_scripts} ${system}
129 fi
```
If you are performing a whole genome polygenic risk score, (like in the [tutorial](Example prs tutorial)) the only useful line here is `128` as `"${Extra_analyses}" = "TRUE"` will divert into gene-set and gene Polygenic risk scores. Pathways = a gene-set polygenic risk score and Genes = a gene polygenic risk score. Both are functional, but as seen on the [Home page](Home) of this wiki, they are not entirely independent of one another, so be wary if you decide to do one of these analyses.  

### Checking code

Now that you should semi-understand what is happening, what you might realise is that in order for individual components to work, you only need to include lines `11 - 46` contain all the information that we need to run any individual script after this point in the workflow. So we have two options; we can either submit a new script using `qsub` in a format like this one:

```bash
 1 #! /bin/bash
  2 
  3 #PBS -q serial
  4 #PBS -P PR54
  5 #PBS -l ncpus=16
  6 #PBS -l mem=40gb
  7 #PBS -l walltime=24:00:00
  8 #PBS -o /home/c1020109/Summary_stats_info_Biobank_PRS
  9 
 10 echo "hi"
 11 
 12 whereami=$(uname -n)
 13 echo "$whereami"
 14 
 15 if [ "$whereami" = "v1711-0ab8c3db.mobile.cf.ac.uk" ]; then
 16 home_OS="/Users"
 17 extra_path="/johnhubert/Documents/PhD_scripts"
 18 system=MAC
 19 
 20 elif [ "$whereami" = "johnhubert-ThinkPad-P50" ]; then
 21 home_OS="/home"
 22 extra_path="/johnhubert/Documents"
 23 system=LINUX # oh god programmers are going to hate me for using this argument
 24 
 25 elif [[ "$whereami" = *"raven"* ]]; then
 26 home_OS=${HOME}
 27 
 28 # extra_path must be NULL or a path
 29 extra_path="/PhD_scripts"
 30 system=LINUX #Too late to change now...its official, Raven runs on Linux because my scripts says so.
 31 fi
 32 
 33 if [[ "${extra_path}" != "NULL" ]]; then
 34 path_to_scripts="${home_OS}${extra_path}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/"
 35 path_to_pathway_scripts="${home_OS}${extra_path}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Pathway_analysis_scripts/"
 36 path_to_gene_scripts="${home_OS}${extra_path}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Gene_analysis_scripts/"
 37 
 38 else
 39 path_to_scripts="${home_OS}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/"
 40 path_to_pathway_scripts="${home_OS}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Pathway_analysis_scripts/"
 41 path_to_gene_scripts="${home_OS}/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/Gene_analysis_scripts/"
 42 fi
 43 
 44 
 45 # Preparation script; only alter if stated within the wiki/tutorial of this software
 46 source ${path_to_scripts}Pipeline_Preparation.sh


 65 parallel ${path_to_scripts}POLYGENIC_RISK_SCORE_ANALYSIS_CLOZUK_PRS_JOB_ARRAY.sh ::: ${Chromosomes_to_analyse[@]} ::: ${Directory_to_work_from} ::: ${path_to_scripts} ::: ${system} ::: ${training_set_name} ::: ${validation_set_name}
```

and everything will still work, as long as our initial run got up to at least line `65` when we submitted the full workflow. This is because lines `1 - 46` define our environment for the workflow and remain constant throughout the entire analysis; and lines `46-65` will define our workflow 'structure' (e.g. our output directories) that we reference in `POLYGENIC_RISK_SCORE_ANALYSIS_CLOZUK_PRS_JOB_ARRAY.sh`.

Workflow managers like [snakemake](http://snakemake.readthedocs.io/en/stable/snakefiles/rules.html) and [Rose](http://docs.arcca.cf.ac.uk/docs/arcca-user-documentation/en/latest/rose_setup.html) do this far better, but are problematic if the end goal is to produce software. I would still highly recommend using them if designing a similar workflow on a supercomputer without concerns for making software.

Alternatively, if you, like me, hate "working blind" we can set up an interactive session on raven:

 * First switch to our working directory (eg from the [tutorial](Example prs tutorial))  

``` bash  
cd /scratch/$USER/PRS_tutorial/
```

* Run an interactive session:  

``` bash
qsub -I -q serial -l mem=46gb -l ncpus=16 -l walltime=8:00:00 -P PR54

```
* copy and paste **lines `10 - 46`** from the previous code block

* run through line by line of `POLYGENIC_RISK_SCORE_ANALYSIS_CLOZUK_PRS_JOB_ARRAY.sh`

### Arguments in Config file.

Another source of errors are usually mistyping the arguments within `PRS_arguments_script.sh`

Please refer to the [Configuration](Configuration help) part of the wiki to debug.


And that is it! There might be other sources of problems not covered here, but this guide should get you up to speed to at least get started with solving problems on producing your own polygenic risk scores! Thank you for reading/ putting up with all this computational nomenclature!

 