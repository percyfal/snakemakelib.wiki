The intended usage is that the user first creates a Snakefile for use
with a particular dataset/problem. Thereafter, include statements are
used to include rules of interest. Here, we include the rules for the
aligner `bwa`:

    #-*- snakemake -*-
    # Snakefile example
    
    # Add path to snakemakelib, unless installed in a virtualenv or similar
    sys.path.append('/path/to/snakemakelib')
    # Include settings and utilities
    include: "/path/to/snakemake/rules/settings.rules"
    include: "/path/to/snakemake/rules/utils.rules"
    # Include rules for bwa
    include: "/path/to/snakemake/rules/bio/ngs/align/bwa.rules"

Snakemake includes options to view tasks:

    snakemake -l

The `bwa_mem` rule comes from `bwa.rules`. In addition, the rules file
`utils.rules` included above defines convenience rules for viewing
more detailed rule information. For instance, the rule `rule_ll` shows
the following:

    snakemake rule_ll

This rule prints the docstring and the definitions of the `input`,
`output`, and `shell` parameters. In the example above, we see that
the output looks like `{prefix}.bam`, where `{prefix}` is a wildcard
that matches a given pattern in the input. To see what they look like
in this example, run 

    snakemake test.bam

As its name implies, Snakemake works like GNU Make in that one seeks
to build a target output, in this case `test.bam`. Had the files
`test_1.fastq.gz` and `test_2.fastq.gz` been present, the rule
`bwa_mem` had run the command defined in the `shell` section.
