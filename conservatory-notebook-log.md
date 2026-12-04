# Gen885-Conservatory
## Step 1. Set up working directory and clone github repository
```
ssh morven@128.104.98.49

mkdir -p ~/projects/conservatory_analysis
cd ~/projects/conservatory_analysis
git clone https://github.com/idanefroni/Conservatory.git
```
## Step 2. Install the required dependencies
Creating a separate Conda environment rather than installing new programs in the base environment. The conda environment was build using the ./buildCondaEnvironment script in the `Conservatory directory`.

```
conda create --name conservatory --file buildCondaEnvironment

 To activate this environment, use
#
#     $ conda activate conservatory
#
# To deactivate an active environment, use
#
#     $ conda deactivate
```

## Step 3. Download the genomes to the genomes/family directory
For each genome, conservatory requires three files: the genome fasta file (bgziped), an annotation GFF3 file, and the protein sequence file. Files should be named `genomename.fasta.gz`, `genomename.genes.gff3` and `genomename.proteins.fasta`, respectively. Genomes were downloaded from [solpangenomics database](https://solpangenomics.com/dist/pages/downloads/index.php)

Create genomes/family directory in the `Conservatory directory` in the lab computer (not research drive).
```
mkdir -p genomes/Solanaceae 
```

I have predownloaded and extracted 14 genomes on my Mac for previous OrthoFinder analysis. And I transferred the following folders to the research drive. 

```
cd /Users/morven/Desktop/PhD/Courses/3_2026Fall/GEN885/Project/data/0_raw_genomes_from_solpan

(base) morven@Morvens-MacBook-Air 0_raw_genomes_from_solpan % ls
Phygri1.3.fixed.genome_annotation	Sinsanum.genome_annotation
Sabutiloides.genome_annotation		SlycopersicumM82.genome_annotation
Samericanum.genome_annotation		Smammosum.genome_annotation
Scitrullifolium.genome_annotation	SmuricatumHap2.genome_annotation
Scleistogamum.genome_annotation		Sprinophyllum.genome_annotation
Setuberosum.genome_annotation		Squitoense.genome_annotation
Shavanense.genome_annotation		Srobustum.genome_annotation
```

Create the output directory on research drive. The output directory is `/mnt/researchdrive/jwsatterlee/morven/Gen885/Solanaceae/`
```
mkdir -p ../Solanaceae 
```

In addtion to the three files: `genomename.fasta.gz`, `genomename.genes.gff3` and `genomename.proteins.fasta`, I also prepared cds file for later generation of neutral model for phyloP. 

Then run:
```
for entry in \
    "Sabutiloides Sabutiloides" \
    "Samericanum Samericanum" \
    "Scitrullifolium Scitrullifolium" \
    "Scleistogamum Scleistogamum" \
    "Setuberosum Setuberosum" \
    "Shavanense Shavanense" \
    "Sinsanum Sinsanum" \
    "SlycopersicumM82 Slycopersicum" \
    "Smammosum Smammosum" \
    "SmuricatumHap2 Smuricatum" \
    "Sprinophyllum Sprinophyllum" \
    "Squitoense Squitoense" \
    "Srobustum Srobustum" \
    "Phygri1.3.fixed Pgrisea"
do
    read source genome <<< "$entry"

    folder="${source}.genome_annotation"

    echo "Processing $source -> $genome"
    # Compress genome FASTA with bgzip
    bgzip -c "${folder}/${source}.fasta" \
        > "../Solanaceae/${genome}.fasta.gz"

    # Copy and rename GFF3
    cp "${folder}/${source}_genes.gff3" \
       "../Solanaceae/${genome}.genes.gff3"

    # Copy and rename protein FASTA
    cp "${folder}/${source}_proteins.fasta" \
       "../Solanaceae/${genome}.proteins.fasta"

    # Copy and rename CDS FASTA
    cp "${folder}/${source}_cds.fasta" \
       "../Solanaceae/${genome}.cds.fasta"

done
```

Transfer the prepared files from research drive to the Linux server.
```
cp -v /mnt/researchdrive/jwsatterlee/morven/Gen885/Solanaceae/* ~/projects/conservatory_analysis/Conservatory/genomes/Solanaceae/
```

## Step 4. Set up the genome_database.csv file

>#### From the github page—This is a comma-delimited text file with the following fields:
>1. Genome - a unique genome name (must match the name of the genome data files)
>2. Species - the names of the species. Multiple genomes can be assigned to one species. Conservatory will select the best genome for the species on a gene-by-gene basis.
>3. Family - the name of the species family. A family (which does not have to correspond to a taxonomic family) is a group of genomes that can be compared to one reference genome by sequence alignment. For plants, this means usually less than 60 million years of divergence.
>4. ReferenceGenome - Depreceated
>5. UpstreamLength - length of gene upstream region to search for the specific genome. Leave this blank, and the processGenome script will fill this field automatically based on genome characteristics
>6. DownstreamLength - length of gene downstream region to search for the specific genome. Leave this blank, and the processGenome script will fill this field automatically based on genome characteristics.
>7. GeneNameField - the field in the GFF3 file CDS line containing the gene name
>8. GeneProcessingRegEx - A regular expression that specifies what characters to delete from the gene name to generate a simple gene name which is used to match gene and protein names.
>9. Gene2SpeciesIdentifiedString - Deprecated
>10. ProteinProcessingRegEx - A regular expression that specifies what characters to delete from the protein name to generate a simple protein name. This is used to match gene and protein names.
>11. Classification - Six-level classification, separated by dashes, that specify the phylogenic classification of the genome. e.g. Embryophyta-Tracheophytes-Angiosperms-Dicots-Asterids-Solanaceae

> #### My interpretations
> - Deprecated field can be left blank
> - **GeneNameField:** Conservatory's `buildFootprint` script specifically reads the CDS records in the GFF3 file; CDS records with the same `Parent` value (Ex. `Parent=mRNA:Phygri_01g000010.1`) are assigned to the same normalized identifier, and the start and end site from the first and the last CDS, respectively, will be used. *Therefore, the resulting gene footprint will be the CDS segments including introns (?).*
> - **GeneProcessingRegEx:** process the extracted `Parent` value from GeneNameField. Ex. `mRNA:Phygri_01g000010.1` &#8594; `\.[0-9]+$` &#8594; `mRNA:Phygri_01g000010`
> - **ProteinProcessingRegEx:** process the first whitespace-delimited identifier from each Protein FASTA header. Ex. `>mRNA:Phygri_01g000010.1` &#8594; `\.[0-9]+$` &#8594; `mRNA:Phygri_01g000010`

```
cd ~/projects/conservatory_analysis/Conservatory

# Back up the original genome_database.csv file:
cp genome_database.csv genome_database.original.csv
```

Check gene and protein identifiers across all 14 genomes.
```
for gff in genomes/Solanaceae/*.genes.gff3
do
    genome=$(basename "$gff" .genes.gff3)

    echo "===== $genome ====="

    echo "GFF3 CDS Parent:"
    awk -F '\t' '$3=="CDS" {
        split($9, attrs, ";")
        for (i in attrs)
            if (attrs[i] ~ /^Parent=/)
                print attrs[i]
        exit
    }' "$gff"

    echo "Protein FASTA ID:"
    grep -m 1 '^>' \
        "genomes/Solanaceae/${genome}.proteins.fasta"
done
```
After checking, the naming convention of GFF3 file CDS feature Parent vaule and the protein fasta header are consistent across all 14 genomes. 

Therefore, we use the following:
>GeneNameField = Parent

>GeneProcessingRegEx = `\.[0-9]+$`

>ProteinProcessingRegEx = `\.[0-9]+$`

Create `genome_database.csv`
```
# First, write the header:
cat > genome_database.csv <<'EOF'
#Genome,Species,Family,ReferenceGenome(Deprecated),UpstreamLen,DownstreamLen,GeneNameField,GeneProcessingRegEx,Gene2SpeciesIdentifierString(Deprecated),ProteinProcessingRegEx,Classification
EOF

# Then add all 14 genomes using a loop:
for genome in \
    Pgrisea \
    Sabutiloides \
    Samericanum \
    Scitrullifolium \
    Scleistogamum \
    Setuberosum \
    Shavanense \
    Sinsanum \
    Slycopersicum \
    Smammosum \
    Smuricatum \
    Sprinophyllum \
    Squitoense \
    Srobustum
do
    printf '%s,%s,Solanaceae,,,,Parent,\\.[0-9]+$,,\\.[0-9]+$,Embryophyta-Tracheophytes-Angiosperms-Dicots-Asterids-Solanaceae\n' \
        "$genome" "$genome" >> genome_database.csv
done
```

## Step 5. Generate a phylogenetic tree 

For each family, generate a phylogenetic tree of all species in the family in Newick format and store it as "<family>.tree" in the genomes directory.

This is best done using an alignment of known ortholog protein sequences, but can also be constructed using prior knowledge. The tree does not need to be calibrated - this will be done by Conservatory. The directory currently has the trees for all families used in the paper.

**I constructed the species tree using prior phylogenetic knowledge.**

```
cd ~/projects/conservatory_analysis/Conservatory

# Create the tree file:
cat > genomes/Solanaceae.tree <<'EOF'
(Pgrisea,((Samericanum,(Smuricatum,(Setuberosum,Slycopersicum))),(Sabutiloides,(Shavanense,(Srobustum,((Squitoense,Smammosum),(Scitrullifolium,(Scleistogamum,(Sinsanum,Sprinophyllum)))))))));
EOF
```

## Step 6. Build the genome database for a reference genome

./processGenomes --reference `referenceGenomeName` --threads `number of threads`
	
This will process all the genomes in the `genome_database.csv` file for a specific reference. It will create orthologs files and regulatory sequence databases. processGenomes will not overwrite existing genome databases and indexes. To do so, use the --force or --force-orthology flag. For more info, see processGenomes --help
    
For this project, I used Sprinophyllum and Slycopersicum as reference genomes. *But, still needs to research more on how to choose reference genomes.*

```
cd ~/projects/conservatory_analysis/Conservatory

# Activate environment:
conda activate conservatory

# Add executable permission to processGenomes script:
chmod +x processGenomes
```
```
./processGenomes --help

Conservatory version 2.0.1

processGenomes

	--conservatory-dir	Path of the main conservatory directory. See README for directory structure. (DEFAULT: current directory)
	--genome-database		Genome database file name (DEFAULT: genome_database.csv).
	--genome		Limit genome processing to a specific genome (DEFAULT process all genomes). Incompatible with --family 
	--family		Limit genome processing to a specific family (DEFAULT process all genomes). Incompatible with --genome 
	--reference		Reference genome name.
	--blast-threads		Number of threads to use (DEAFULT: 4). 
	--blast-processes		Number of blast processes to use (DEAFULT: 4). 
	--force			Force rebuilding of all databases file (except orthology).
	--force-orthology	Force rebuilding orthology database.
	--force-run		Do not verify the status of the last run.
				[WARNING: This can cause data corruption if two processGenomes processes are starting in parallel.
				Only use if you know what you are doing]
	--verbose		Output extra progress messages.
	--help			Prints this message.
```

Create the missing directory to store the BLAST databases under genomes and temporary directory under Conservatory.
```
mkdir -p genomes/blastdb

mkdir -p tmp
```

The `buildCondaEnvironment` file from step 2 did not install agat into the built conservatory conda env, thus, adding it here.
```
conda install \
  -p /home/morven/conda-envs/conservatory \
  -c conda-forge \
  -c bioconda \
  agat
```

Add executable permission to `processGenomes` required sctipts in the scripts directory.
```
chmod +x scripts/buildOrthologDB \
         scripts/buildRegulatorySeqDB \
         scripts/buildFootprint
```

Run `processGenomes` for two reference genomes.
```
# Run reference 1: Sprinophyllum 
./processGenomes \
  --reference Sprinophyllum \
  --blast-threads 4 \
  --blast-processes 4 \
  --verbose

# Run reference 2: Slycopersicum
./processGenomes \
  --reference Slycopersicum \
  --blast-threads 4 \
  --blast-processes 4 \
  --verbose
```
**20261112:** The genome.fasta.gz files made previously in step 2 were empty, resulting in failed `processGenomes` run with invalid intermediate outputs. So I revised the step 2 and overwrote the Solanaceae folder with correct files. I also added tmp dir under Conservatory directory. I then rerun the `processGenomes` script with --force option as follows:

```
Rerun reference 1: Sprinophyllum (took 4 hours)
./processGenomes \
    --reference Sprinophyllum \
    --blast-threads 4 \
    --blast-processes 4 \
    --force \
    --force-orthology \
    --verbose 

Run reference 2: Slycopersicum (no need to use --force; took 4.5 hours) 
./processGenomes \
    --reference Slycopersicum \
    --blast-threads 4 \
    --blast-processes 4 \
    --verbose 
```
## Step 7. Generate a neutral model for phyloP 
Generate a neutral model for phyloP under the name <family>.mod and place it in the genomes directory. Conservatory can try a generate a neutral model automatically based on 4-fold codon variants. For that, you need the CDS sequences for each genome named `genomename.cds.fasta` in the family directory. If such a file does not exist, processGenome will attempt to generate it automatically during setup.

* First, determine the orthology by CNS alignments by running `'buildConservation --just-family'` for all genes in the genome. This can be done by looping over all genes in the reference and running
	`./scripts/buildConservation --reference <referenceGenomeName> --just-family --locus <geneID> [--tmp-dir $TMPDIR]`
    
    This computes the alignments for all genes in the genome. Depending on genome size and computer resources, this can take hours to days. This part is best performed in parallel. We use the processConservation job located in the jobs directory.
    ```
    cd ~/projects/conservatory_analysis/Conservatory
    conda activate /home/morven/conda-envs/conservatory

    # Make bundled FastML scripts executable:
    chmod +x scripts/fastml
    
    # Tried the following 2 commands, but keep showing errors 
    ./scripts/buildConservation --help
    perl ./scripts/buildConservation --help

    # Install missing dependencies into the conservatory environment based on the errors 

    conda install -c conda-forge -c bioconda perl-statistics-basic

    conda install -c conda-forge -c bioconda perl-app-cpanminus
    cpanm Algorithm::NeedlemanWunsch

    # Check if the script is executable or not after fixing missing dependencies
    perl ./scripts/buildConservation --help
    ```
    ```
    Output of 'perl ./scripts/buildConservation --help'

    Missing parameter: must supply both reference genome and locus.
    
    buildConservation --reference <familyName> --locus <Locus>


	--reference	Reference genome name (REQUIRED). Genomes must be processed with processGenome --global for the reference genome before running buildConservation.
	--locus			Locus in the reference genome for the family (REQUIRED).
	--conservatoryDirectory		Path of the main conservatory directory.
	--force		Overwrite existing CNS file.
	--just-family		Only build family alignments (without CNS analysis).

		Alignment options

	--min-identity-family		Minimum identity for alignments within the family. Default is 70.
	--min-identity-globa		Minimum identity for alignments of CNS for genomes outside the family. Default is 60.
	--min-align-threshold-family		Mimimum alignment score threshold for within family alignments. Default is 2000.
	--min-align-threshold-global		Mimimum alignment score threshold for global alignments. Default is 1600.
	--min-phylop-score		Minimum phyloP score to consider as significant CNS (default: 1.5).
	--min-deep-cns-coverage		Mimimum alignment coverage for deep CNS (Expressed as ratio of CNS length: 0-1). Default is 0.2.
	--min-species-per-conservation-level		Species number filter for level conservation. Defines the mimimum number of species a CNS has to be found it to allow a certain conservation level. A string of 6 comma delimited values. Default is 150,100,100,50,5,5.
	--min-orf-length		Minimum length (in bp) of ORF to identify in CNS. Deafult is "auto" which is automatically calculated based on expected random ORF occurance in data.
	--atrich-length-filter		Length of AT-rich strech to mask (Default 10).
	--cns-merge-length		Merge CNSs which distance apart is less than this parameter (Default 5).
	--no-position-filter		Do not filter CNS conservation based on relative position to the gene (allow CNSs to move up/down stream to the gene).
	--skip-missing-genomes		If genome information can't be found, skip and continue analysis (DEFAULT: Terminate with error message),
	--tmp-dir		Specify the temporary directory (DEFAULT is alignments/<referenceName>/tmp).
	--keep-tmp		Do not delete all the temporary files produced in the temporary directory.

		General options

	--verbose		Output extra messages.
	--help			Prints this message.
    ```
    ```
    cat genomes/Solanaceae/Slycopersicum.footprint.gff3 \
    | sed 's/.*-//' \
    | xargs -P 8 -I {} bash -c '
        echo "START processing {}"

        perl ./scripts/buildConservation \
            --reference Slycopersicum \
            --just-family \
            --locus "{}"

        echo "FINISHED running {}"
    '

	# Checking progress -- Note: This step crashed after processing 762 genes; I am still troubleshooting. 
	find alignments/Slycopersicum -maxdepth 1 -name '*.CREorthologs.txt' | wc -l
	find alignments/Slycopersicum -maxdepth 1 -name '*.up.fasta' | wc -l
	find alignments/Slycopersicum -maxdepth 1 -name '*.down.fasta' | wc -l

    ```

* After alignments have been computed, you can build the model and calibrate the tree using `./script/buildModel --reference <referenceGenomeName> --tree <treeFileName>`

   The model will be placed in the genomes directory.
   ```


   ```