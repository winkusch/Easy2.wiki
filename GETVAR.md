FUNCTION | PARAMETER | DEFAULT | DESCRIPTION |			
--- | --- | --- | --- |
GETVAR | --colInMarker |  | Column name of the input marker column.  |
GETVAR | --strMarker |  | marker column |
GETVAR | --blnTry2Combine | TRUE |  |
GETVAR | --strAlleleRef |  |  |
GETVAR | --colInA1 |  | Column name of the input Allele1. |
GETVAR | --colInA2 |  | Column name of the input Allele2 |
GETVAR | --acolInFreq |  | "array of frequency columns (separated by ';') that may be adjusted to certain allele |"
GETVAR | --acolInBeta |  | "array of effect size columns (separated by ';') that may be adjusted to certain allele |"
GETVAR | --acolInOr |  | Array of multiple odds ratio columns that refer to the given alleles. In case the allele direction will be switched in order to match the reference alleles, ALL these columns will be adjusted for the respective SNPs by changing the odds ratio as: ORAdjusted = 1/OR. |
GETVAR | --blnUseA1only | FALSE |  |