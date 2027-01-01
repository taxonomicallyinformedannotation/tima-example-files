# tima-example-files

Example inputs and cached tables for
[tima](https://github.com/taxonomicallyinformedannotation/tima). `tima` downloads
files from the `main` branch by name (`inst/paths.yaml` and documentation
examples in `tima`), so do not rename or move them. The cached tables save more
than one hour on a first build.

| File | Content |
| --- | --- |
| `example_features.csv` | mzmine feature table |
| `example_metadata.tsv` | Sample to organism table |
| `example_metadata_unrecognized.tsv` | The same table with another organism |
| `example_spectra.mgf`, `example_spectra_mini.mgf` | MS/MS spectra, full (16,282) and reduced (81) |
| `example_spectra_ms1.mgf` | A single MS1 entry without peaks |
| `example_sirius_5.zip`, `example_sirius_6.zip` | SIRIUS 5 and 6 results |
| `example_lib_mini_rt.tsv` | Retention time library |
| `spectral_lib_mini_neg.mgf`, `spectral_lib_mini_pos.mgf`, `spectral_lib_mini_with_rt.mgf` | Small spectral libraries |
| `processed.csv.gz` | Cache of processed structures |
| `wikidata_spectral_5607185_prepared.tsv.gz` | Prepared structures of the in silico library (<https://doi.org/10.5281/zenodo.5607185>) |
| `data/interim/` | Intermediate `tima` tables used in its documentation examples; most are truncated to about 100 rows |

`tima::get_example_files()` downloads the features, metadata, spectra, SIRIUS
results and, on request, the library with retention times.
