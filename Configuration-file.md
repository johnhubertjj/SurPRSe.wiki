# Preparing the config file
While not ideal, all preparations for the pipeline should be completed within _PRS\_arguments.sh_ and _PRS\_Pipeline\_for\_local.sh_

in _PRS\_arguments.sh_ **ONLY** change arguments after:
> if [ "$whereami" = '\*raven\*' ]; then

and before the first instance of:

> elif [ "$whereami" = 'v1711-0ab8c3db.mobile.cf.ac.uk' ]; then


## Arguments

**Using\_raven**: tells the workflow whether you are running the analysis on raven. Always keep this as TRUE for now.  

**path\_to\_PRS\_scripts**: location of this git repository on raven  

**path\_to\_validation\_dataset**: path and plink prefix for **Test dataset**. File format must be the same as input into the --bfile argument to plink.  

* The file format can be one set of plink files (aka one set of .bim/.bed/.fam)
 * **NOTE** if this is the case, all analysis in the workflow is is split by chromosome, please set the split\_by\_chromosome\_required argument to **TRUE** 
* Also accepts plink files separated into chromosomes in normal plink format or compressed (ONLY .tar.gz)
 * If input files are compressed, the compressed volume and the prefix of the file names within the compressed volume **MUST** match this argument      
 * **NOTE** if this is the case, the split\_by\_chromosome\_required argument **MUST BE** set to **FALSE**

**path\_to\_training\_dataset**: path to the **Training dataset** for input into polygenic risk score. Accepts tab-delimited text files or .gz files.

**DO NOT ALTER path\_to\_PGC\_conversion, path\_to\_CLOZUK\_conversion, path\_to\_MAGMA\_scripts**: placeholders for extra QC steps in the future and functionality for comparisons to MAGMA.

**path\_to\_stationary\_data**: Location of standardised files for input into your Polygenic risk score analysis: please use in the following format (for now:)

> ${HOME}/path/to/stationary/data 

**path\_to\_covariate\_file**: Location of population covariates to adjust Polygenic risk score if required. Tab-delimited format with columns: FID IID PC1 PC2 etc... 

> ${path\_to\_stationary\_data}**covarate\_file**

**path\_to\_chromosome\_length\_file**: Placeholder containing information for length of chromosome, **ignore for now**

**path\_to\_new\_fam\_file**: Location of alternative fam file in case of plink files from meta-analysis or use of an alternatve phenotype: please use the format above replacing the covariate file with plink fam file 

**path\_to\_gene\_annotation\_file**: Path to the gene.loc format file. please use format stated in _path\_to\_covariate\_file_ and refer to the set-up in the [tutorial](Example prs tutorial)

**training\_set\_name**: User defined name for the **Training** dataset in the polygenic risk score. Does not have to match the file name but **MUST NOT** include any delimiters.  

**validation\_set\_name**: User defined name for the **Test** dataset in the polygenic risk score. Does not have to match the file name but **MUST NOT** include any delimiters.  

**DO NOT ALTER: training\_set\_original\_filename, validation\_set\_full\_name\_without\_chromosome, validation\_set\_usually\_genotype, validation\_set\_usually\_genotype\_serial or training\_set\_usually\_summary**

**ldsc**: path to location of ld-score regression program on the server, more information about this in the future.

**Pathway\_filename**: path to gene-set file describing the locations of genes within gene-sets. Must be in format: gene-set gene

* For each gene, the specified gene-set name is repeated on each row until the gene-set is complete
 * Gene set names would be preferable without any special characters except underscores for delimiters

**Gene\_location\_filename**: Name of Gene location file. Either in MAGMA 1.6 .gene.loc fileformat or with the following columns: ENTREZ\_GENE\_ID, CHR, BP\_START, BP\_END, STRAND, GENE\_NAME. Ensure extension to file is also included and the BPSTART and BPEND are of gene boundaries if you wish to utilise extended gene boundaries (see Gene\_regions argument)  
 
**split\_by\_chromosome\_required**: if plink files are already split by chromosome, please set to FALSE (without quotes), if one set of plink files is provided, please set to TRUE (also without quotes)

**Missing\_geno**: check for missingness in SNP calling, remove SNPs with a low genotyping rate? (either TRUE or FALSE)

**genotype\_missingness\_check**: value set for the `--geno` argument in plink 1.9, must be provided if `Missing\_geno=TRUE`

**HWE_thresh**: p-value threshold for input into `--hwe` argument in plink 1.9. Performs the Hardy-Weinberg exact test

**hwe_p_test**: either "midp" or NULL; another option for `--hwe`

**include_noncntrl**: either "include-nonctrl" or NULL

**MAF\_summary**: Do you want to check the minor allele frequency in the summary stats dataset? (either TRUE or FALSE)

**MAF\_threshold**: threshold of SNPs to remove based on their minor allele frequency. Every SNP below this threshold will be removed (please set between 0 and 1; recommended threshold is 0.1)

**MAF\_genotype**: Do you want to check the minor allele frequncy in the genotype test dataset? (either TRUE OR FALSE)

**INFO\_summary**: INFO score QC? (either TRUE OR FALSE)

**INFO\_threshold**: What INFO score threshold do you want to use? Every SNP below this threshold will be remove. (recommended to be at least above 0.6)

**SE\_summary**: do you want to QC on standard error? (either TRUE or FALSE)

**SE\_threshold**: what SE threshold do you want to use? Every SNP above this threhold will be removed. (must not be lower than 0)

**Raven\_out\_info\_directory**: **DO NOT ALTER**

**Chromosomes\_to\_analyse**: which chromosomes do you want to analyse? Must be in the form of an array, but bash functions allowed (eg. (\`seq 1 22\`))

**p1**: p-value threshold one for intelligent pruning in plink

**p2**: p-value threshold two for intelligent pruning in plink

**r2**: r2 value threshold for intelligent pruning in plink

**window**: size of window for intelligent pruning in plink. scale to KB.

**Leave Multiple\_Training\_set\_tables and Running\_in\_Serial unaltered for now**

**sig\_thresholds**: p-value thresholds for polygenic risk score. must be an array.

**sig\_thresholds\_lower\_bounds**: element-by-element lower bound for match-up to plink's p value threshold value. must equal the length of sig\_thresholds and also be an array.

**Extra\_analysis**: Do you want to perform more than the standard whole genome polygenic risk score? (either TRUE or FALSE)

**Name\_of\_extra\_analysis**: State either "Genes", "Pathways" or an array of (Genes Pathways)

**randomise**: do you want to perform permutation analysis on a pathway-specific polygenic risk score?

**permutations**: number of iterations to permute the pathway specific polygenic risk score.

**Magma\_validation\_set\_name**: **DO NOT ALTER**

**Use\_files\_for\_pattern\_matching\_make\_list**: DO NOT CHANGE: this is linked to the gene-set polygenic risk scores and more specifically creating randomised Gene-sets while keeping tracks of the thousands of Polygenic risk scores being produced.

**Gene\_regions**: use gene boundaries as limits or include extended transcription regions? either normal, extended or both. (either TRUE or FALSE)

**whole\_genome\_genic**: perform the whole genome polygenic risk score wihthin genic limits? (either TRUE or FALSE)

**Gene\_specific\_PRS**: perform a polygenic risk score per gene? (either TRUE or FALSE)
