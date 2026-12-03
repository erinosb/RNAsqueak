# RNAsqueak
A paired-end RNA-seq pipeline designed for the Colorado State University course DSCI512: RNA sequencing data analysis 

----

*This is a simple set of wrappers and tools for RNA-seq analysis. These tools were designed for the DSCI512 RNA-seq analysis class at Colorado State University. These tools are designed to be run on the ALPINE High Performance Compute System at the University of Colorado Boulder. These scripts can be modified for your own HPC system.*

**Course Website:** [DSCI512: RNA-seq data analysis](https://github.com/erinosb/CSU-2026FA-DSCI-512_RNA_sequencing_data_analysis/tree/main)

-----

# Installation

Use **git clone** to obtain the scripts.

```bash
$ git clone <paste path to github repository here>
```

<details>
  <summary>Click for more details </summary>


  * Locate the green **code** button on the top right of this page. Click it.
  * Click on the clipboard icon. This will save a github URL address to your clipboard.
  * Switch over to your terminal 
  * Navigate into your desired directory
  
```bash
$ git clone <paste path to github repository here>
```

> [!TIP]
> For this class, you will do this within your 02_scripts subdirectory.

**Explore what you obtained.**

Notice that instead of having a single script, you now have a few scripts. 

You have an **execute** script. This script will act in a **two step** method. The `execute` script executes either the `analyze` shell script or the `cleanup` shell script. 

There is a fourth script called **merge_counts_files.sh** that can be run as a standalone script later. 

Let's copy all four scripts into the parent directory. This will create duplicate copies for you to customize and use while retaining a backup copy in this subdirectory.

```bash
$ cd RNAsqueak
$ cp execute_pipeline.sbatch ..
$ cp *.sh ..
$ cd ..
```
</details>

-----

# Dependencies

This script requires the following software installed and ready to go:

| Software Package  | What it does | Reference |
|-------------------|--------------|----------------------|
| [fastp](https://github.com/opengene/fastp) | quality control | Chen et al., 2025 |
| [bwa](https://github.com/lh3/bwa) | alignment | Li et al., 2009 |
| [hisat2](https://daehwankimlab.github.io/hisat2/) | alignment | Kim eta l., 2019 |
| [bedtools](https://bedtools.readthedocs.io/en/stable/) | genomics file conversion | Quinlan et al., 2010 |
| [samtools](https://github.com/samtools/samtools) | genomics file conversion | Danecek, et al., 2021 |
| [subread](https://subread.sourceforge.net/) | tabulation | Liao, et al., 2013 |
| [deeptools](https://github.com/deeptools/deepTools) | heatmaps & file conversion | conda |

-----

# Roadmap

<p align="center">
<img width="75%" alt="RNAsqueak roadmap" src="images/RNAsqueak_map.png">
</p>

-----

# Instructions - How to Modify & Run this Pipeline
 
To run this script...
 
1. [Set up a directory structure](https://github.com/erinosb/RNAsqueak#1-set-up-a-directory-structure)
2. [Ensure you have fastq files in your 01_input folder](https://github.com/erinosb/RNAsqueak#2-ensure-you-have-fastq-files-in-your-01_input-folder)
3. [Create a metadata file](https://github.com/erinosb/RNAsqueak#3-create-a-metadata-file)
4. [Gather the genome files you'll need](https://github.com/erinosb/RNAsqueak#4-gather-the-genome-files-youll-need)
   - Download your genome (.fasta files)
   - Build an index out of your genome (.ht2 files)
   - Download (or obtain) an annotation file (.gtf or .gff)
5. [Modify the **execute** script](https://github.com/erinosb/RNAsqueak#5-modify-the-execute-script)
6. [Modify the **analyzer** script.](https://github.com/erinosb/RNAsqueak#6-modify-the-analyzer-script)
    - Point it to the genome, index, .gtf, input folder, and .fastq files
7. [Run the script](https://github.com/erinosb/RNAsqueak#7-run-the-scripts)
8. [Merge the counts files](https://github.com/erinosb/RNAsqueak#8-merge-the-counts-files)
9. [Clean up the project](https://github.com/erinosb/RNAsqueak#9-clean-up-the-project)
 
----

## 1. Set up a directory structure

This script is designed to be run with a directory structure like so:

```bash
$ cd <yourDesiredDirectory>            # Navigate to your desired directory
$ ls
01_input 02_scripts 03_output          # Create the following directory structure if you don't already have it
```

  * **01_input** - place your .fastq files and metadata file here
  * **02_scripts** - copy the scripts for this analysis to this directory
  * **03_output** - output will populate here based on date. 

> [!TIP]
> For this class, the scripts should be located in 02_scripts

----

## 2. Ensure you have fastq files in your 01_input folder

Move your .fastq files to `01_input`. Let's make sure you have .fastq files in your **01_input** directory:
 
```bash
$ cd <yourinputdirectory> # Navigate your input directory
$ ls                      # Do you see paired .fastq files here?
```

See [Data Acquisition](https://github.com/erinosb/CSU-2026FA-DSCI-512_RNA_sequencing_data_analysis/blob/main/01_modules/Week2/2-4_Data_Acquisition.md) for more information on obtaining .fastq files from the SRA repository. 
 
---- 
 
## 3. Create a metadata file
 
Within your 01_input directory, create a metadata file. See [The Pipeline](https://github.com/erinosb/CSU-2026FA-DSCI-512_RNA_sequencing_data_analysis/blob/main/01_modules/Week2/2-5_Pipeline.md) for more detailed information on the metadata file. 

**Your Metadata document should be in the form:**

| Column | Contents | Example |
| --- | --- | --- |
| 1 | 1st .fastq file | SRR5832182_1.fastq | 
| 2 | 2nd .fastq file | SRR5832182_2.fastq | 
| 3 | A short name for each sample - short alphnumeric sorting numbers & letters | EG01 | 
| 4 | A long name for each sample - with condition info | 01_Ecoli_15_1 | 
| 5 | condition #1 | 	Ecoli | 
| 6 | condition #2 (the number of conditions you have will determine how many total column you will have) | 15 | 
| 7 | replicate # | 1 |

> [!NOTE]
> If you only have one condition (strain, for example), you won't need column # 6.

**Example: metadata_gomezOrte.txt file**

```bash
$ more metadata_gomezOrte.txt
SRR5832182_1.fastq	SRR5832182_2.fastq	EG01	01_Ecoli_15_1	Ecoli	15	1
SRR5832183_1.fastq	SRR5832183_2.fastq	EG02	02_Ecoli_15_2	Ecoli	15	2
SRR5832184_1.fastq	SRR5832184_2.fastq	EG03	03_Ecoli_15_3	Ecoli	15	3
SRR5832185_1.fastq	SRR5832185_2.fastq	EG04	04_Ecoli_20_1	Ecoli	20	1
SRR5832186_1.fastq	SRR5832186_2.fastq	EG05	05_Ecoli_20_2	Ecoli	20	2
SRR5832187_1.fastq	SRR5832187_2.fastq	EG06	06_Ecoli_20_3	Ecoli	20	3
SRR5832188_1.fastq	SRR5832188_2.fastq	EG07	07_Ecoli_25_2	Ecoli	25	1
SRR5832189_1.fastq	SRR5832189_2.fastq	EG08	08_Ecoli_25_1	Ecoli	25	2
SRR5832190_1.fastq	SRR5832190_2.fastq	EG09	09_Ecoli_25_3	Ecoli	25	3
SRR5832191_1.fastq	SRR5832191_2.fastq	EG10	10_Bsubtilis_15_1	Bsubtilis	15	1
SRR5832192_1.fastq	SRR5832192_2.fastq	EG11	11_Bsubtilis_15_2	Bsubtilis	15	2
SRR5832193_1.fastq	SRR5832193_2.fastq	EG12	12_Bsubtilis_15_3	Bsubtilis	15	3
SRR5832194_1.fastq	SRR5832194_2.fastq	EG13	13_Bsubtilis_20_1	Bsubtilis	20	1
SRR5832195_1.fastq	SRR5832195_2.fastq	EG14	14_Bsubtilis_20_2	Bsubtilis	20	2
SRR5832196_1.fastq	SRR5832196_2.fastq	EG15	15_Bsubtilis_20_3	Bsubtilis	20	3
SRR5832197_1.fastq	SRR5832197_2.fastq	EG16	16_Bsubtilis_25_1	Bsubtilis	25	1
SRR5832198_1.fastq	SRR5832198_2.fastq	EG17	17_Bsubtilis_25_2	Bsubtilis	25	2
SRR5832199_1.fastq	SRR5832199_2.fastq	EG18	18_Bsubtilis_25_3	Bsubtilis	25	3
```

> [!TIP]
> Make sure your metadata file is located in `01_input`

See [The Pipeline](https://github.com/erinosb/CSU-2026FA-DSCI-512_RNA_sequencing_data_analysis/blob/main/01_modules/Week2/2-5_Pipeline.md) for more detailed information on the metadata file.

----


## 4. Gather the genome files you'll need

   - Download your genome (.fasta files)
   - Build an index out of your genome (.ht2 files)
   - Download (or obtain) an annotation file (.gtf or .gff)
   - Know the paths of these files 

See [Building Indexes](https://github.com/erinosb/CSU-2026FA-DSCI-512_RNA_sequencing_data_analysis/blob/main/01_modules/Week2/2-6_Building_Indexes.md) for more detailed information on this proccess.  


----

## 5. Modify the **execute** script

**How it works:**

The execute script, `execute_pipeline.sbatch` is designed to run on the ALPINE HPC system, but can easily be modified for other systems. It takes samples and runs them, in an array fashion, through the pipeline. The pipeline is written out in the script `analyze_RNAsqueak.sh`.

To run the analysis, you will modify the execute script (this step) and analyzer script (step 6) and run them (step 7) like so:

<p align="center">
<img width="85%" alt="RNAsqueak roadmap" src="images/RNAsqueak_analyze.png">
</p>

  - Open the **execute_pipeline.sbatch** script in a text editor.
  - Add your e-mail if you'd like to receive e-mail updates when your job completes
  - Most importantly, replace <metadatafile> with a path to your metadata file. 
  - Mine looks like:

```bash
metadata="../01_input/metadata_gomezOrte.txt"
```

  - Ensure you have the analyzer script set to run and the cleanup script set off (commented out). You should see a pound sign in front of the cleanup script line. 

-----
 
## 6. Modify the **analyzer** script

  - Modify the **analyze_RNAsqueak.sh** file in a text editor.
  - Within the MODIFY THIS SECTION part of the code, replace <yourinputdir> with a path to your input directory. 
  - Within the MODIFY THIS SECTION part of the code, replace <hisatpath/prefix> with the path to your hisat2 indexes and the prefix for your hisat2 indexes.
  - Within the MODIFY THIS SECTION part of the code, replace <genome.fa> with the path to your genome fasta file.
  - Within the MODIFY THIS SECTION part of the code, replace <annotation.gtf> with the path to your annotation file.
  - Mine ended up looking like:

```bash
 
####### MODIFY THIS SECTION #############

#The input samples live in directory:
inputdir="../01_input"

#This is where the ht2 files live:
hisat2path="/scratch/alpine/erinnish@colostate.edu/DSCI512/PROJ02_ce11IndexBuild/ce11"

#This is where the genome sequence lives:
genomefa="/scratch/alpine/erinnish@colostate.edu/DSCI512/PROJ02_ce11IndexBuild/ce11_wholegenome.fa"

#This is where the gtf file lives:
gtffile="/scratch/alpine/erinnish@colostate.edu/DSCI512/PROJ02_ce11IndexBuild/ce11_annotation_ensembl_to_ucsc.gtf"

```

> [!TIP]
> For the class, these paths should all be easily found in your paths.txt file

-----

 ## 7. Run the scripts
 
   - On the ALPINE HPC system, simply run the scripts by executing:

```bash
$ sbatch --array=0-17 execute_pipeline.sbatch
```
 
> [!NOTE]
> The option --array=0-m is set such that m = `<number of samples>` - 1. 


**Did it work?**

  - If it worked, you should have a directory in your output file labeled with today's date.
  - Within that output directory, you should have folders for different steps of the pipeline `01_fastp`, `02_hisat2`, etc. 
  - Within the first two sub-directories, you should have files corresponding to samples `EG01` and `EG02`. 

-----

## 8. Merge the counts files

In the next step of our project, we will need the counts.txt files that are located in `03_feature` sub-directory. They are typically arranged like so...

```bash
$ tree 03_output
2026-11-28_output/
├── 01_fastp
├── 01_hisat2
├── 03_feature
│   ├── EG01_counts.txt
│   ├── EG01_counts.txt.summary
│   ├── EG02_counts.txt
│   ├── EG02_counts.txt.summary
│   ├── EG03_counts.txt
│   ├── EG03_counts.txt.summary
│   ├── EG04_counts.txt
│   └── EG04_counts.txt.summary
└── 04_samtools
```


 These are each separate. To merge them into a single file for download, we need to run a quick little merge script.

  - Open the file **merge_counts_files.sh**
  - Modify the MODIFY THIS SECTION part to match A) the date of your output folder and B) your metadata file.
  - Run the script like so...

```bash
$ bash merge_counts_files.sh
```

The resulting `merged_counts.txt` file is located in the same `~/03_output/<date>/03_features/` directory with the individual `counts.txt` files.

-----

## 9. Clean up the project

I included a script that automates the process of compressing files and deleting temp files. This is located in the same directory you cloned from github. This script runs like so...

<p align="center">
<img width="85%" alt="RNAsqueak roadmap" src="images/RNAsqueak_cleanup.png">
</p>

 - Modify the “Modify this Section” part of of `cleanup_RNAsqueak.sh`
 - Optional: Toggle on the line to compress .fastq files (Lines 71 & 76) of `cleanup_RNAsqueak.sh`
 - Modify the execute_pipeline.sbatch script to 1) comment out the line that runs the RNAseq_analyzer script, 2) remove the commenting from the line that runs the cleanup script, and 3) add the metadata path to ~Line26
 - It should now look like this:
   
```bash
######################################################
## Execute the RNA-seq_pipeline to run the pipeline ##
######################################################

# Execute this script to analyze samples in your metadata file
#bash analyze_RNAsqueak.sh $SLURM_NTASKS $line 


#############################
# Optional Clean Up Script  #
#############################

## Execute the cleanup script to zip .fastq files and delete extra files
bash cleanup_RNAsqueak.sh $line 

```

Again, run with:

```
$ sbatch --array=0-17 execute_pipeline.sbatch
```

------

# Output 

**The fastp, hisat2, featureCounts, and file conversion output files for all samples will be found in 03_output:**

It will look like so after running the cleanup script:

```bash
$ tree 03_output
2026-11-28_output/
├── 01_fastp
│   └── EG01
│       ├── EG01_report.html
│       └── EG01_report.json
├── 02_hisat2
│   └── EG01_summary.txt
├── 03_feature
│   ├── 2026-11-28_merged_counts.txt
│   ├── EG01_counts.txt
│   └── EG01_counts.txt.summary
└── 04_samtools
    ├── EG01_sort.bam
    ├── EG01_sort.bam.bai
    └── EG01_sort.bw
```

**If you run merge_count_files.sh, the output will be found here:**

```bash
2026-11-28_output/
└── 03_feature
    └── 2026-11-28_merged_counts.txt
```

**Next steps**

  - Use the `merged_counts.txt` and `metadata_file.txt` as input for a DESeq2 analysis to normalize the samples and identify differentially expressed genes between conditions.
  - Use the .bw and .bam files to view lovely genome browser shots using `UCSC Genome Browser` or `IGV`. 

------

# Credits


**Author:** Erin Osborne Nishimura, PhD

**Affiliation:** Colorado State University


------

# Citation

A simple acknowledgement to Erin Osborne Nishimura in pubications is the most that is required. 

Please acknowledge ALPINE using the following acknowledgement and citation in your manuscripts:

> “This work utilized the Alpine High-Performance Computing resource at the University of Colorado Boulder. Alpine is jointly funded by the University of Colorado Boulder, the University of Colorado Anschutz, Colorado State University, and the National Science Foundation (award 2201538).”

  - Citation: University of Colorado Boulder Research Computing. (2023). Alpine. University of Colorado Boulder. https://doi.org/10.25811/k3w6-pk81

------

# References

Chen S. fastp 1.0: An ultra-fast all-round tool for FASTQ data quality control and preprocessing. iMeta 4.5 (2025): e70078 https://doi.org/10.1002/imt2.70078

Danecek P, Bonfield JK, Liddle J, Marshall J, Ohan V, Pollard MO, Whitwham A, Keane T, McCarthy SA, Davies RM, Li H. Twelve years of SAMtools and BCFtools. Gigascience. 2021 Feb 16;10(2):giab008. doi: 10.1093/gigascience/giab008. PMID: 33590861; PMCID: PMC7931819.

Deboutte W, Salatino A, Maier W, Videm P, Navandar M, Erikson G, Momin S, Caballero-Perez J, Rabbani L, Lopez-Delisle L, Grüning B, Manke T. deepTools4: Faster, Scalable, and Modernized Genomic Data Analysis. bioRxiv. 2026 Nov 13. doi:10.64898/2026.11.11.765524

Kim D, Paggi JM, Park C, Bennett C, Salzberg SL. 2019. Graph-based genome alignment and genotyping with HISAT2 and HISAT-genotype. Nat Biotechnol 37: 907–915. 10.1038/s41587-019-0201-4

Li H. and Durbin R. (2009) Fast and accurate short read alignment with Burrows-Wheeler Transform. Bioinformatics, 25:1754-60. [PMID: 19451168]

Liao Y, Smyth GK, Shi W. The Subread aligner: fast, accurate and scalable read mapping by seed-and-vote. Nucleic Acids Res. 2013 May 1;41(10):e108. doi: 10.1093/nar/gkt214. Epub 2013 Apr 4. PMID: 23558742; PMCID: PMC3664803.

Quinlan AR, Hall IM. BEDTools: a flexible suite of utilities for comparing genomic features. Bioinformatics. 2010 Mar 15;26(6):841-2. doi: 10.1093/bioinformatics/btq033. Epub 2010 Jan 28. PMID: 20110278; PMCID: PMC2832824.

Ramírez F, Ryan DP, Grüning B, Bhardwaj V, Kilpert F, Richter AS, Heyne S, Dündar F, Manke T. deepTools2: a next generation web server for deep-sequencing data analysis. NAR. 2016 Apr 13. doi:10.1093/nar/gkw257


-----

# Contact 

Please contact Erin Osborne Nishimura for inquiries on this pipeline. 