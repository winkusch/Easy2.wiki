FUNCTION | PARAMETER | DEFAULT | DESCRIPTION |			
--- | --- | --- | --- |
AFCHECK | --colRefFreq |  | Column name of the reference allele-frequency.  |
AFCHECK | --blnWriteOutlier | TRUE | Boolean value to indicate whether outlying SNPs that differ > numLimOutlier in terms of allele frequency from the reference frequency, should be written to a separate file in the output path. Optional. Default: 1. Please use: [0|1]. |
AFCHECK | --blnRemoveOutlier | FALSE | Boolean value to indicate whether outlying SNPs that differ > numLimOutlier in terms of allele frequency from the reference frequency, should be excluded from the input.  Optional. Default: 0. Please use: [0|1]. |
AFCHECK | --numLimOutlier | 0.2 | Allele frequency difference threshold that will be used to define outliers. The number of outlying SNPs will be written to the REPORT and the outlying SNPs itself will be written to a separate file in the output directory. Optional. Default: 0.2 |
AFCHECK | --blnPlotAll | TRUE | Boolean value to indicate whether all SNPs should be plotted. If set to 0, ONLY outlying SNPs that differ > numLimOutlier in terms of allele frequency from the reference frequency, will be plotted. Optional. Default: 0 (only outlier are drawn). Please use: [0|1]. |
AFCHECK | --colInFreq | , | Column name of the input allele-frequency. In case the allele direction will be switched in order to match the reference alleles, this column will be adjusted for the respective SNPs by (1-colInFreq). |
AFCHECK | --strTag | AFCHECK | Tag for the function step that will be added to related variables in the REPORT and to related output to ensure unique and easily recognizable file names and REPORT variable names. |
AFCHECK | --strDefaultColour | INHERITED | default colour |
AFCHECK | --numDefaultSymbol | INHERITED | defulat symbol |
AFCHECK | --numDefaultCex | INHERITED | default cex |
AFCHECK | --arcdColourCrit | INHERITED | array of R code expressions with criteria for varying colours |
AFCHECK | --astrColour | INHERITED | array of colours according to criteria |
AFCHECK | --strAxes | INHERITED |  |
AFCHECK | --strXlab | INHERITED | Plot x axis label |
AFCHECK | --strYlab | INHERITED | Plot y axis label |
AFCHECK | --arcdAdd2Plot | INHERITED | array of R code expressions that will be added to the plot (eg text(…)) |
AFCHECK | --strFormat | INHERITED | graphic file format |
AFCHECK | --rcdExclude | INHERITED |  |
AFCHECK | --numCexAxis | INHERITED | cex for axis |
AFCHECK | --numCexLab | INHERITED | cex for lables |
AFCHECK | --numWidth | INHERITED | Width of the plot in pixel.  |
AFCHECK | --numHeight | INHERITED | Height of the plot in pixel.  |
AFCHECK | --anumParMar | INHERITED | array of four 'par' parameters |
AFCHECK | --anumParMgp | INHERITED | array of three 'mgp' parameters |
AFCHECK | --strParBty | INHERITED | plot param 'bty' |
AFCHECK | --blnGrid | INHERITED |  |
AFCHECK | --strMode | INHERITED |  |