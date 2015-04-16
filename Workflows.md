<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#orgheadline1">1. scRNAseq</a></li>
<li><a href="#orgheadline2">2. ATAC-seq</a></li>
<li><a href="#orgheadline3">3. methylseq</a></li>
<li><a href="#orgheadline4">4. variation</a></li>
<li><a href="#orgheadline5">5. halo</a></li>
<li><a href="#orgheadline6">6. BROAD<sub>rnaseq</sub></a></li>
</ul>
</div>
</div>

# scRNAseq<a id="orgheadline1"></a>

Single-cell RNA sequencing workflow. This workflow is based on a setup
by Åsa Björklund.

    # -*- snakemake -*-
    import os
    from snakemakelib.bio.ngs.targets import generic_target_generator
    from snakemakelib.config import update_sml_config, get_sml_config, sml_base_path
    
    # Working directory
    workdir: os.path.join(sml_base_path(), "data/projects", "J.Doe_00_01")
    
    # Customize workflow
    custom_config = {
        'bio.ngs.align.star' : {
            'star_index' : {
                'options' : '--genomeSAindexNbases 9',
            },
        },
        'bio.ngs.rnaseq.rnaseqc' : {
            'home' : os.getenv("RNASEQC_HOME", '/datad/opt/bioinfo/RNA-SeQC'),
        },
        'bio.ngs.settings' : {
            'fastq_suffix' : ".fastq.gz",
            'sample_organization' : "Illumina@SciLife", 
            'samples' : config.get("samples",['P001_101', 'P001_101']),
            'flowcells' : config.get("flowcells", ['120924_AC003CCCXX', '121015_BB002BBBXX']),
            'lanes' : config.get("lanes", ['1', '1']),
            'db' : {
                'ref' : os.path.join(sml_base_path(), "data/genomes/Hsapiens/hg19/seq/chr11.fa"),
            },
            'annotation' : {
                'transcript_annot_gtf' : os.path.join(sml_base_path(), "data/genomes/Hsapiens/hg19/annotation/gencode.v7.annotation.chr11.gtf"),
            },
        },
        'bio.ngs.qc.picard' : {
            'home' : os.getenv("PICARD_HOME"),
        },
        'comp.settings' : {
            'python2' : {
                'activate_cmd' : "source ~/.virtualenvs/devel2.7/bin/activate", 
            },
        },
    }
    
    update_sml_config(custom_config)
    
    # Include the workflow rules
    include: os.path.join(sml_base_path(), "workflows/bio", "scrnaseq.workflow")

# ATAC-seq<a id="orgheadline2"></a>

Implementation of workflow in Buenrostro et al 2013 for ATAC-seq.

# methylseq<a id="orgheadline3"></a>

Bisulfite-sequencing analysis workflow.

# variation<a id="orgheadline4"></a>

Run GATK best practice pipeline for variant calling.

# halo<a id="orgheadline5"></a>

To be reimplemented from biomake.

# BROAD<sub>rnaseq</sub><a id="orgheadline6"></a>
