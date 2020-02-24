# Testing Y Chromosome Probes
In the methylation data for females, signals from Y chromosome probes are detected. To remove these, an appropriate detection p-value is selected (refer pipeline.R, line 44). However, to check whether there are any Y chromosome probes homologous to the X chromosome, we have BLASTed the Y chromosome probe sequences with the X chromosome sequence from HG19 (NCBI Accession ID CM000685.1).

## The results show zero hits.

This means there are no Y chromosome probes that are likely to map to X chromosome regions.

To stay on the safe side, we have also run a BLAST of the same probes against the entire HG19 reference (except Y chromosome) sequence obtained from [NCBI](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.13/).

## The results show one match on chromosome 15.

The probe **cg13618458** matches 100 % with a region within chromosome 15.
