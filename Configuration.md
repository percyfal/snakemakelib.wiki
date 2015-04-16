<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#orgheadline1">1. Implementation</a></li>
<li><a href="#orgheadline2">2. The default configuration</a></li>
<li><a href="#orgheadline3">3. Viewing the default configuration</a></li>
<li><a href="#orgheadline4">4. User-defined configuration</a></li>
<li><a href="#orgheadline5">5. Loading configuration from a yaml file</a></li>
</ul>
</div>
</div>

The purpose of snakemakelib is to build a library of rules that can be
reused without actually writing them anew. The motivation is that only
parameters, e.g. program options, inputs and outputs, of a rule change
from time to time, but the rule execution is identical. Therefore, my
aim is to provide a very simplistic configuration interface in which
the rule parameters can be modified with simple strings.

# Implementation<a id="orgheadline1"></a>

The backbone configuration object is the class *BasicConfig*, which is
a modified *dict* class. 

It does simple type checking and basically ensures that the user only
can modify keys that have already been defined. (latter not true)

It overrides the *\_<sub>getitem</sub>\_\_*, *\_<sub>setitem</sub>\_\_*, and *update* methods,
ensuring that all entries are *BasicConfig* objects. An auxiliary
function *update<sub>sml</sub><sub>config</sub>* populates the backend configuration
whenever a include statement loads a rules file. Another feature is
that entries can point to regular python functions.

# The default configuration<a id="orgheadline2"></a>

Each rule file consists of rules and an accompanying *default
configuration*. The latter ensures that all rules have sensible
defaults set, regardless whether the user decides to modify them or
not. In principle, a rule file has two parts:

1.  default configuration
2.  rules

    namespace
        section/parameter
            parameter

The *namespace* is an identifier for the rules file, and should be
named `path.to.rules`, where `path` and `to` are directory names
relative to the rules root path. The *section/parameter* is either a
parameter related to the program, or a subprogram which in turn can
have *parameters* assigned to it. The configuration default in
`bwa.rules` is

    config_default = { 
        'bio.ngs.align.bwa' : {
            'cmd' : "bwa",
            'index' : index,
            'threads' : sml_config['bio.ngs.settings']['threads'],
            'options' : "-M",
            'mem' :{
                'options' : "",
            },
        },
    }

The namespace is `bio.ngs.align.bwa`, reflecting the fact that the
rules file is located in the folder `rules/bio/ngs/align` and is named
`bwa.rules`. `sml_config` is a reference to the backend global
*BaseConfig* object that stores all loaded rule configurations.
Incidentally, this example shows another key idea of the
configuration, namely that some options inherit from rules files
higher up in the file hierarchy. The rules file
`rules/bio/ngs/settings.rules` contains a generic configuration that
is common to all ngs rules. This implementation makes it possible to
override settings for specific programs, like for instance the
`threads` parameter above.

# Viewing the default configuration<a id="orgheadline3"></a>

`utils.rules` defines a rule `conf` that can be used to view the
current configuration of included files:

    snakemake conf

The output is section according to *namespace*, i.e. the rules file.
Furthermore, Snakemake defines its own global configuration variable
*config* that can be accessed via the command line. At the end of file
`rules/bio/ngs/settings.rules`, three Snakemake *config* options have
been added that are useful in the context of ngs:

    # Add configuration variable to snakemake global config object
    config['lanes'] = []
    config['samples'] = []
    config['flowcells'] = []

# User-defined configuration<a id="orgheadline4"></a>

A user can modify the configuration by defining a *BaseConfig* object
and updating the `sml_config` object mentioned in the previous
section. This is done in the Snakefile that uses `include` statements
to include rules files, and must be done **before** any `include`
statement. The reason is that when a rules file is included, the
default configuration values are compared to the existing
`sml_config`. If the user has defined custom configurations, these
will take precedence over the default values. If no custom
configuration exists, the default values are applied.

As an example, imagine we want to change the options to `-k 10 -w 50`
for `bwa mem` in the example Snakefile above. The modified Snakefile
would then look as follows:

    #-*- snakemake -*-
    # Snakefile example
    # Add path to snakemakelib, unless installed in a virtualenv or similar
    sys.path.append('/path/to/snakemakelib')
    
    # Import config-related stuff
    from snakemakelib.config import init_sml_config, update_sml_config, BaseConfig
    my_config = BaseConfig({
        'bio.ngs.align.bwa' : BaseConfig({
            'mem' : BaseConfig({
                'options' : "-k 10 -w 50",
            }),
        })
    })
    
    # Initialize configuration
    init_sml_config(my_config)
    
    # Include settings and utilities
    include: "/path/to/snakemake/rules/settings.rules"
    include: "/path/to/snakemake/rules/utils.rules"
    # Include rules for bwa
    include: "/path/to/snakemake/rules/bio/ngs/align/bwa.rules"

Currently, it is necessary to use exactly the same structure as that
of the default configuration for the relevant sections.

# Loading configuration from a yaml file<a id="orgheadline5"></a>
