## If running on Raven - Gene-set polygenic risk score 

This tutorial will run a polygenic risk score testing on the [1000genomes](http://www.internationalgenome.org/category/phase-3/)<sup>1</sup> data and training on the [iPSYCH 2017 Autism spectrum disorder GWAS](https://www.med.unc.edu/pgc/files/resultfiles/iPSYCH-PGC_ASD_Nov2017_readme.pdf)<sup>2</sup>  

Gene-sets will be taken from the [IQ3 GWAS](https://www.biorxiv.org/content/early/2017/09/06/184853.1) <sup>3</sup>.

The following is very similar to [The whole genome PRS tutorial](Example prs tutorial) but full steps are provided in case you came here first.

### Preamble; set up analysis structure on raven

clone git repository to your home directory on raven:
```bash
cd ${HOME}
git clone http://gitlab.psycm.cf.ac.uk/john/Schizophrenia_PRS_pipeline_scripts.git
```
Make a Stationary file folder separate from where the analysis is run, move gene locations file<sup>3</sup> there

```bash
mkdir Stationary_data
wget https://ctg.cncr.nl/software/MAGMA/aux_files/NCBI37.3.zip
mv NCBI37.3.zip Stationary_data
cd Stationary_data
unzip NCBI37.3.zip
rm NCBI37.3.zip
```

Copy the annotation file from the repo into the `Stationary_data` directory:

```bash
cp ~/Schizophrenia_PRS_pipeline_scripts/Data/IQ_2018_biorxiv_genesets.txt ~/Stationary_data
```

Make a new directory in scratch to store your input data:  


```bash
mkdir /scratch/$USER/PRS_tutorial/
```

Copy our datasets to your scratch folder:


```bash 
cp /neurocluster/databank/2-genotypes/open-access/1000-genomes-project/phase3/data/ftp.1000genomes.ebi.ac.uk/eur-1000g-phase3-chrall-mac5.{bim,fam,bed,log} /scratch/$USER/PRS_tutorial

cp /neurocluster/databank/1-summary/open-access/grove-ripke-als-2017/data/iPSYCH-PGC_ASD_Nov2017.tsv.gz /scratch/$USER/PRS_tutorial/

```

### vim
 
I've used vim here but use your own preferential text-editor: (eg nano, gedit) 
 
Tutorial on vim here: http://www.openvim.com/  

tl:dr:  

* open vim editor with `vim /path/to/file.ext`
* go to INSERT mode by pressing **i** on keyboard
* make alterations using the red cursor 
* exit INSERT mode by pressing **ESC**  
* save and exit the file by typing `:wq`  
 
 
**OPTIONAL**
You can set up line numbers in vim, on the command line type:  

```bash
vim ~/.vimrc
```

INSERT this line into the file:
```bash
set number
```

Type the command `:wq` to save your changes and exit  

### GUI
You can also use a GUI if preferred:

[WinSCP](https://winscp.net/eng/download.php) has a decent text editor if your OS is windows.  

* Click on the file in question
* the line numbers will show at the bottom
* press **CTRL + S** to save to the server

[Cyberduck](https://cyberduck.io/) works okay on a Mac  

* right-click on the file
* select **Edit With** option
* I would use the text-editor
* save as normal (**Command + S**)  

### Preparing scripts  

Open PRS_arguments_script.sh  

```bash
vim ~/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/PRS_arguments_script.sh 
 
```

### **Check the following arguments on PRS_arguments_script.sh and change if needed**  
The arguments file is suited towards [Example prs tutorial](Example prs tutorial)  
Line numbers are included for reference  

### **ENSURE YOU CHECK EACH LINE**    

```bash
 21   path_to_PRS_scripts="${HOME}/Schizophrenia_pipeline_scripts/"

 24   path_to_validation_dataset="/scratch/$USER/PRS_tutorial/eur-1000g-phase3-chrall-mac5"
 25   path_to_training_dataset="/scratch/$USER/PRS_tutorial/iPSYCH-PGC_ASD_Nov2017.tsv.gz"

 40   training_set_name="iPsych_GWAS"
 41   validation_set_name="thousand_genomes"

 56   Pathway_filename="IQ_2018_biorxiv_genesets.txt"
 57   Gene_location_filename="NCBI37.3.gene.loc"
 58   calculate_indep_SNPs=FALSE

 61   split_by_chromosome_required=TRUE

 98   Extra_analyses=TRUE
 99   Full_genome_PRS_extra_analysis=TRUE
100   Name_of_extra_analysis=(Pathways Genes)
101   randomise=FALSE

110   Gene_regions=both # either ( "extended" "normal" "both" )
111   whole_genome_genic=TRUE
112   Gene_specific_PRS=FALSE

115   MAGMA_gene_set_analysis=FALSE
```

Open the backbone script: PRS_Pipeline_for_local.sh  

```bash
vim ~/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/PRS_Pipeline_for_local.sh
  
```  
 
**Change the following section to suit your own profile on PRS_Pipeline_for_local.sh**

<pre><bash>
#PBS -q serial
#PBS -P <b>Insert Project ID eg: PR54</b>
#PBS -l ncpus=16
#PBS -l mem=40gb
#PBS -l walltime=24:00:00
#PBS -o <b>Insert verbose empty log file output eg: /User/c1020109/empty_log_file </b>


echo "hi"
 
whereami=$(uname -n)
echo "$whereami"

if [ "$whereami" = "v1711-0ab8c3db.mobile.cf.ac.uk" ]; then
home_OS="/Users"
extra_path="/johnhubert/Documents/PhD_scripts"
system=MAC

elif [ "$whereami" = "johnhubert-ThinkPad-P50" ]; then
home_OS="/home"
extra_path="/johnhubert/Documents"
system=LINUX
 
elif [[ "$whereami" = `*"raven"*` ]]; then 
home_OS=${HOME}
extra_path=<b>NULL</b>
system=LINUX 
fi

</pre></bash>

**NOTE** if you have stored the git repository somewhere other than `/home/$USER/` please refer to the [Debugging](Debugging_long) thread.


run PRS_pipeline_for_local on scratch  

```bash
cd /scratch/$USER/PRS_tutorial/
```
 
The script will run on the serial queue.

```bash
qsub ~/Schizophrenia_PRS_pipeline_scripts/PRS_set_whole_genome_pipeline/PRS_Pipeline_for_local.sh
```

After this command you should have a print-out of your job-ID to the screen in the format:
`<job-ID>.raven0`

> If you wish to check the status of your job, type:
> ```bash
> qstat serial
> ```
> to find your job compared to others in the server queue and type:
> 
> ```bash
> qstat <job-ID>
> ```
> to get information only for your job  
 
At the end of the analysis, your polygenic risk score profiles will be in the file:
```bash
/scratch/$USER/PRS_tutorial/Collated_PRS_analysis_foriPsych_GWAS_thousand_genomes.txt
```

The log file for all analysis will be in the current working directory (wd):
```bash
/scratch/$USER/PRS_tutorial/thousand_genomes_iPsych_GWAS_PRS_analysis_logfile.txt
```

### Notes

1. Grove, J. et al. bioRxiv 224774 (2017)
 * [link to dataset information](https://www.med.unc.edu/pgc/files/resultfiles/iPSYCH-PGC_ASD_Nov2017_readme.pdf)
 * [link to paper](https://www.biorxiv.org/content/early/2017/11/27/224774)  

2. Auton, A. et al. Nature 526, 68–74 (2015)
 * [link to dataset information](http://www.internationalgenome.org/category/phase-3/)
 * [link to paper](https://www.nature.com/articles/nature15393)  

3. Gene set annotation file downloaded from MAGMA:
 * de Leeuw, C. A. et al. PLOS Comput. Biol. 11, e1004219 (2015)
 * [link to gene-set annotation file location](https://ctg.cncr.nl/software/MAGMA/aux_files)
 * [link to paper](http://journals.plos.org/ploscompbiol/article?id=10.1371%2Fjournal.pcbi.1004219)

Thank you to Matthew Smith and Branduff McAllister for testing/giving feedback on the suitability of this tutorial.