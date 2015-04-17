# Tutorial #

The intended usage is that the user first creates a Snakefile for use
with a particular dataset/problem. Thereafter, include statements are
used to include rules of interest.

The tutorial Snakefiles can be found in the `examples` directory.

## A simple example ##

Let's start by writing a Snakefile that includes the rules for the
aligner `bwa`.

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

    $ snakemake -l

	conf
		Print global configuration settings for loaded rules
	conf_sections
		Print configuration sections. TODO: insert docstring from each rule file without running an import statement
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
	bwa_mem
		Run bwa mem

The `bwa_mem` rule comes from `bwa.rules`. Note that also rules for
samtools are present; these have been included via an include
statement in `bwa.rules`. In addition, the rules file `utils.rules`
included above defines convenience rules for viewing more detailed
rule information. For instance, the rule `rule_ll` shows the
following:

    $ snakemake rule_ll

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
	bio.ngs.align.bwa
	=================
	bwa_mem

		Run bwa mem
		input: {prefix}_1.fastq.gz {prefix}_2.fastq.gz
		output: {prefix}.bam
		shell: bwa mem -t {threads}  bwa/ {prefix}_1.fastq.gz {prefix}_2.fastq.gz | samtools view -Sb - > {prefix}.bam

	bio.ngs.tools.samtools
	======================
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
`output`, and `shell` parameters. In the example above, we see that
the output for rule `bwa_mem` looks like `{prefix}.bam`, where
`{prefix}` is a wildcard that matches a given pattern in the inputs.
To see what they look like in this example, run

    $ snakemake test.bam

    MissingInputException in line 37 of /path/to/snakemakelib/bio/ngs/align/bwa.rules:
    Missing input files for rule bwa_mem:
    test_1.fastq.gz
    test_2.fastq.gz

As its name implies, Snakemake works like GNU Make in that one seeks
to build a target output, in this case `test.bam`. Had the files
`test_1.fastq.gz` and `test_2.fastq.gz` been present, the rule
`bwa_mem` had run the command defined in the `shell` section:

	bwa mem -t {threads}  bwa/ test_1.fastq.gz test_2.fastq.gz | samtools view -Sb - > test.bam

where `{threads}` will be substituted for the number of threads
configured for bwa. Note that the index is `bwa/` as no reference has
yet been configured. We'll see in the next example how these can be
configured. For now, we can have a look at what is configured as follows:

	$ snakemake conf

	Snakemake global configuration variables
	========================================
	 regions : []
	 runs : []
	 samples : []
	 section : 

	Top-level configuration variables
	=================================

	bio.ngs.settings
	================
		aligner : bwa
		annotation : {'annot_label': '', 'transcript_annot_gtf': ''}
		center : 
		db : {'dbsnp': '', 'ref': '', 'build_config': None, 'build': ''}
		fastq_suffix : .fastq.gz
		inputdir : .
		java : {'java_tmpdir': '/tmp', 'java_mem': '6g'}
		read1_label : _1
		read1_suffix : .fastq.gz
		read2_label : _2
		read2_suffix : .fastq.gz
		regions : []
		rnaseq : {'quantification': ['rsem']}
		runs : []
		sample_column_map : {}
		sample_organization : sample
		sampleinfo : 
		sampleorg : sample_organization(raw_run_re={}, run_id_re={}, sample_re={})
		samples : []
		sequence_capture : {'bait_regions': '', 'target_regions': ''}
		threads : 8
	bio.ngs.align.bwa
	=================
		cmd : bwa
		index : <function index at 0x7fe523d37158>
		mem : {'options': ''}
		options : -M
		threads : 8
	bio.ngs.tools.samtools
	======================
		cmd : samtools
		index : {'options': ''}
		options : 
		ref : 
		threads : 8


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
