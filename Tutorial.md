# Tutorial #

The intended usage is that the user first creates a Snakefile for use
with a particular dataset/problem. Thereafter, include statements are
used to include rules of interest.

The tutorial Snakefiles can be found in the `examples` directory.

## A simple example ##

Here, we include the rules for the aligner `bwa`:

    #-*- snakemake -*-
    # Snakefile example

	from snakemakelib.config import sml_rules_path

    # Include settings and utilities
	include: os.path.join(sml_rules_path(), "utils.rules")
	include: os.path.join(sml_rules_path(), "bio/ngs/settings.rules")
    # Include rules for bwa
	include: os.path.join(sml_rules_path(), "bio/ngs/align/bwa.rules")

Here, we make use of a function `sml_rules_path` which dynamically
calculates the absolute installation path of the `snakemakelib/rules`
directory. Snakemake includes options to view tasks:

    snakemake -l

	conf
		Print global configuration settings for loaded rules
	conf_sections
		Print configuration sections. TODO: insert docstring from each rule file without running an import statement
	rule_t
		Print rules sorted by rule file, including input/output information
	rule_ll
		Print rules sorted by rule file, including input/output information
	rule_l
		Print rules sorted by rule file, excluding input/output information
	samtools_sam2bam
		Convert sam file to bam
	samtools_gene_region_from_bam
		Extract gene region from bam file
	samtools_index
		Run samtools index
	samtools_bam_bai_index
		Run samtools index, appending bai to bam
	bwa_mem
		Run bwa mem

The `bwa_mem` rule comes from `bwa.rules`. In addition, the rules file
`utils.rules` included above defines convenience rules for viewing
more detailed rule information. For instance, the rule `rule_ll` shows
the following:

    snakemake rule_ll

	Provided cores: 1
	Job counts:
		count	jobs
		1	rule_ll
		1
	rule rule_ll:
	utils
	=====
	conf

		Print global configuration settings for loaded rules
	conf_sections

		Print configuration sections. TODO: insert docstring from each rule file without running an import statement
	rule_l

		Print rules sorted by rule file, excluding input/output information
	rule_ll

		Print rules sorted by rule file, including input/output information
	rule_t

		Print rules sorted by rule file, including input/output information
	bio.ngs.align.bwa
	=================
	bwa_mem

		Run bwa mem
		input: {prefix}_1.fastq.gz {prefix}_2.fastq.gz
		output: {prefix}.bam
		shell: bwa mem -t {threads}  bwa/ {prefix}_1.fastq.gz {prefix}_2.fastq.gz | samtools view -Sb - > {prefix}.bam

	bio.ngs.tools.samtools
	======================
	samtools_bam_bai_index

		Run samtools index, appending bai to bam
		input: {prefix}.bam
		output: {prefix}.bam.bai
		shell: samtools  index {prefix}.bam

	samtools_gene_region_from_bam

		Extract gene region from bam file
		input: {prefix}.bam {prefix}.region_{region}.{sfx}.bed
		output: {prefix}.region_{region}.{sfx}.bam
		shell: samtools view  -b -L {prefix}.region_{region}.{sfx}.bed {prefix}.bam > {prefix}.region_{region}.{sfx}.bam

	samtools_index

		Run samtools index
		input: {prefix}.bam
		output: {prefix}.bai
		shell: samtools  index {prefix}.bam

	samtools_sam2bam

		Convert sam file to bam
		input: {prefix}.sam
		output: {prefix}.bam
		shell: samtools view  -Sb {prefix}.sam > {prefix}.bam

	1 of 1 steps (100%) done

This rule prints the docstring and the definitions of the `input`,
`output`, and `shell` parameters. Note that also rules samtools are
present; these have been included via an include statement in
`bwa.rules`. In the example above, we see that the output for rule
`bwa_mem` looks like `{prefix}.bam`, where `{prefix}` is a wildcard
that matches a given pattern in the input. To see what they look like
in this example, run

    snakemake test.bam

    MissingInputException in line 37 of /path/to/snakemakelib/bio/ngs/align/bwa.rules:
    Missing input files for rule bwa_mem:
    test_1.fastq.gz
    test_2.fastq.gz

As its name implies, Snakemake works like GNU Make in that one seeks
to build a target output, in this case `test.bam`. Had the files
`test_1.fastq.gz` and `test_2.fastq.gz` been present, the rule
`bwa_mem` had run the command defined in the `shell` section.

## A slightly more complicated example ##

Coming soon; will include information on

1. how to set the sample organization
2. how to set the default configuration
3. how to write and load a configuration file
4. how to generate targets
5. how to write a custom rule

### Setting the sample organization ###

### Setting the default configuration ###

### Making use of a configuration file ###

### Generating targets ###

### Writing a custom rule ###
