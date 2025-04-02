The main functions in codoff are `codoff_main_coords` and `codoff_main_gbk`. These can be called upon as functions in Python.

## API  

### codoff_main_coords(full_genome_file, focal_scaffold, focal_start_coord, outfile=*None*, plot_outfile=*None*, verbose=*True*)

*A full genome file can be provided in either GenBank or FASTA format. If the latter, pyrodigal is used for gene calling, so it only works for bacteria. Afterwards, coordinates provided by users for the focal region of interest are used to partition which locus tags for CDS features belong to the focal region and which belong to the background genome. It calls the private function _stat_calc_and_simulation() to  perform the main statistical calculations and simulations used for inference of the empirical P-value.*

| Argument | Type | Description | 
| -------- | -------- | ---------- | 
| `full_genome_file`| str | The path to the full genome file in GenBank or format. [_Required_]. |
| `focal_scaffold`|  str | The scaffold identifier for the focal region. [_Required_]. | 
| `focal_start_coord` | int | The start coordinate for the focal region. [_Required_]. | 
| `focal_end_coord` | int | The end coordinate for the focal region. [_Required_]. | 
| `outfile` | str | The path to the output file [_Default is `None`_]. | 
| `plot_outfile` | str | The path to the plot output file. If not provided, no plot will be made [_Default is `None`_]. |
| `verbose` | bool | Whether to print progress messages to stderr [_Default is `True`_]. |

### codoff_main_gbk(full_genome_file, focal_genbank_files, outfile=*None*, plot_outfile=*None*, focal verbose=*True*)

*A full genome and a specific region must each be provided in GenBank format, with locus_tags overlapping. locus_tags in the focal region GenBank that are not in the full genome GenBank will be ignored. It calls the private function _stat_calc_and_simulation() to perform the main statistical calculations and simulations used for inference of the empirical P-value.*

| Argument | Type | Description | 
| -------- | -------- | ---------- | 
| `full_genome_file`| str | The path to the full genome file in GenBank format. [_Required_]. |
| `focal_genbank_files`| list | A list of paths to GenBank files corresponding to the focal region. Note, these should ***not*** be multiple independent BGCs, rather, the ability to take multiple focal region GenBanks is to allow for fragmented pieces of the same BGC due to assembly incompleteness. [_Required]. |
| `outfile` | str | The path to the output file [_Default is `None`_]. | 
| `plot_outfile` | str | The path to the plot output file. If not provided, no plot will be made [_Default is `None`_]. |
| `verbose` | bool | Whether to print progress messages to stderr [_Default is `True`_]. |

## Results

Both functions will return a **dictionary** with the following attributes:

| Key | Value |
| ---- |  ----| 
| 

## Usage examples

```python

```