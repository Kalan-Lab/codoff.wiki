> [!WARNING]
> This page is in progress and pertains to a new version of codoff yet to be released.

The main function in codoff, `codoff_main`, can be called upon as a function in Python.

```
This function computes codon usage differences for a focal 
region with the background genomic context. The function 
computes the codon frequencies for the focal region and the 
background genome, and then computes the cosine distance 
between the two distributions. The function also computes 
an empirical P-value for the observed cosine distance by 
simulating a distribution of cosine distances for 10,000
random permutations where gene order is shuffled.

The function also computes Spearman's rho for the two 
distributions and can plot the distribution of cosine 
distances from simulations.
```

## API

  

The `codoff_main()` function can take in 8 arguments:

* `full_genome_file`: **type str**. The path to the full genome file in GenBank format. [_Required_]
* `focal_scaffold`: **type str**. The scaffold identifier for the focal region [_Default is `None`_].
* `focal_start_coord`: **type int**. The start coordinate for the focal region [_Default is `None`_]. 
* `focal_end_coord`: **type int**. The end coordinate for the focal region [_Default is `None`_].
* `focal_genbank_files`: **type list**. A list of paths to GenBank files corresponding to the focal region. Note, these should not be multiple independent BGCs, rather, the ability to take multiple arguments is meant 
* `outfile`: **type str**. The path to the output file [_Default is `None`_].
* `plot_outfile`: **type str**. The path to the plot output file. If not provided, no plot will be made [_Default is `None`_].
* `verbose`: **type bool**. Whether to print progress messages to stderr [_Default is `True`_].

It will return a **dictionary** with the following attributes:

* ``:

## Usage examples

```python

```