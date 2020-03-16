## _Minfi_'s All-In-One Function

_Minfi_ contains a function `qcReport(rgSet, sampNames = targets$Sample_Name, sampGroups = targets$Sample_Group, pdf = filename)` that performs quality controls on the raw IDAT intensities.

### Density Plot
The first plot it produces is a density distribution of beta values. To obtain beta values,

**Beta value = (methylated intensities) ÷ (methylated intensities + unmethylated intensities)**

The Y-axis corresponds to density, which means the number of elements in the MethylSet (in scientific notation), and the X-axis corresponds to beta value. There should be 2 peaks in the graph, one corresponding to 0% methylation and one for 100% methylation. Ideally, these 2 peaks should have the same density to indicate that there is an equal distribution of methylated and unmethylated CpG regions, as is the case in the DNA.

If the sample groups are given, the density curve for each sample will be coloured according to the group it belongs to (like RA and healthy).

### Density Bean Plot
This is the second plot produced. It can be thought of as a box and whisker plot of the range of beta values per sample. All of the medians should be approximately the same. If they aren't, it means the data needs to be normalise.

### Control Probes Plot
The 450k array contains several internal control probes that can be used to assess the quality control of different sample preparation steps. The values of these control probes are stored in the initial RGChannelSet and can be plotted by using the function controlStripPlot and by specifying the control probe type.

The probes used to generate plots are:

1. **Bisulfite Conversion:** Tests efficiency of bisulphite conversion by query of C/T polymorphism. Indicates methylation at a site known to be methylated. There are 2 types of these probes.
2. **Extension:** Tests efficiency of extension of A, T, C and G nucleotides from a hairpin probe (sample-independent). The perfect match hairpin controls should result in high signal and the mismatch probes in low signal.
3. **Hybridisation:** Tests the overall performance (hybridisation efficiency) of the Infinium assay using synthetic targets (instead of amplified DNA) at 3 concentrations.
4. **Non-polymorphic:** Queries a non polymorphic base A, T, C and G to test methylation at a base in a non-polymorphic region of the genome.
5. **Specificity:** Checks for non-specific detection of methylation signal over unmethylated background. Specificity controls are designed against non-polymorphic T sites (G/T mismatch). There are 2 types of these probes.
6. **Target Removal:** Efficiency of stripping step after extension reaction.

Apart from these probes, there are 2 negative control probes present:

1. **Normalisation:** Randomly permutated bisulphite-converted sequences containing no CpGs. Determines system background.
2. **Staining:** Efficiency and sensitivity of staining step.

Both these negative control probes should not hybridise to DNA. The mean of these probes determines the system background.

_**Sources:**_

1. https://cordis.europa.eu/docs/results/279/279143/final1-final-report-combined-tables-and-figures-and-references.pdf
2. http://www.bristol.ac.uk/caite/geocode/newcastleshortcourse/assaydesignsandprotocols.pdf


## Other Functions From _Minfi_
