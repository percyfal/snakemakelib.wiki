<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#orgheadline2">1. About</a>
<ul>
<li><a href="#orgheadline1">1.1. Comparison with biomake</a></li>
</ul>
</li>
<li><a href="#orgheadline3">2. Disclaimer</a></li>
<li><a href="#orgheadline7">3. Installation</a>
<ul>
<li><a href="#orgheadline4">3.1. Requirements</a></li>
<li><a href="#orgheadline5">3.2. Installation instructions</a></li>
<li><a href="#orgheadline6">3.3. Running the tests</a></li>
</ul>
</li>
<li><a href="#orgheadline8">4. Quickstart</a></li>
</ul>
</div>
</div>

# About<a id="orgheadline2"></a>

[Snakemake](https://bitbucket.org/johanneskoester/snakemake/wiki/Home) library for various applications, with a focus on
bioinformatics and next-generation sequencing.

The Snakemake rules contain general recipies for commonly used
applications and bioinformatics programs. The use cases reflect the
needs I've had and do by no means have a comprehensive coverage.
Nevertheless, many commands are so commonly used that the recipes may
be of general interest.

## Comparison with [biomake](https://github.com/percyfal/biomake)<a id="orgheadline1"></a>

snakemakelib is basically a port of the rules in [biomake](https://github.com/percyfal/biomake) to [Snakemake](https://bitbucket.org/johanneskoester/snakemake/wiki/Home).
The design principles are similar in that my aim is to compile a
library of rules that can be reused and configured via a simple
configuration interface.

# Disclaimer<a id="orgheadline3"></a>

Use the rules at your own risk, and make sure you understand them
before running any commands. I take no responsibility if you'd happen
to run a `snakemake clean` in an inappropriate location, removing
precious data in the process. You have been warned!

# Installation<a id="orgheadline7"></a>

## Requirements<a id="orgheadline4"></a>

-   Snakemake version >= 3.2 that supports the global `config` variable.
-   Python version >= 3.3. This may require setting up a virtual
    environment for python3+.

Obviously you also need working installations of the programs whose
rules you wish to make use of.

## Installation instructions<a id="orgheadline5"></a>

Clone the repository <https://github.com/percyfal/snakemakelib> to an
appropriate location:

    git clone https://github.com/percyfal/snakemakelib /path/to/snakemakelib

Then either 

-   add the path to your Snakefile, or
-   run `python setup.py install` (`python setup.py develop` for
    development installation)

## Running the tests<a id="orgheadline6"></a>

Issue 

    cd /path/to/snakemakelib/tests
    nosetests -v -s

to run a suite of smaller tests. To run a working pipeline, issue

    nosetests --attr=slow

# Quickstart<a id="orgheadline8"></a>

Probably the best way to get started is to run a real example. See the
[repaper](<https://github.com/percyfal/repaper>) repository for
workflows that should work out of the box.
