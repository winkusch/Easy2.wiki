FUNCTION | PARAMETER | DEFAULT | DESCRIPTION |			
--- | --- | --- | --- |
INDEP | --rcdCriterion | character | Criterion that defines SNPs to be used for independentisation. Required |
INDEP | --arcdCriterion |  | array of R expression criteria |
INDEP | --acolPval |  | array of P Value columns |
INDEP | --astrPvalTag |  | tag for indep p value |
INDEP | --astrTag |  |  |
INDEP | --anumPvalLim | 1 | array of Pvalue limits |
INDEP | --colInChr |  | Column name of the input chromosome.  |
INDEP | --colInPos |  | Column name of the input position column.  |
INDEP | --numPosLim | 500000 |  |
INDEP | --numPosRegionExtension | -1, |  |
INDEP | --acolIndep |  | array of columns that will be used for independization (minimized or maximized per region) |
INDEP | --astrIndepTag |  | tag for indep |
INDEP | --anumIndepLim | 1 | array of numeric values for independentization limit |
INDEP | --strIndepDir | min | indep direction (min or max) |
INDEP | --fileRecombRate |  |  |
INDEP | --colRecombRateChr | chr |  |
INDEP | --colRecombRatePos | position |  |
INDEP | --colRecombRate | COMBINED_rate.cM.Mb. |  |
INDEP | --numRecombRateLim | 20 |  |
INDEP | --fileClumpBed |  |  |
INDEP | --fileClumpSample |  |  |
INDEP | --numR2Thrs | 0.2 |  |
INDEP | --blnParal | FALSE | logical whetehr process should be parallelized by chromosome |
INDEP | --pathLibLoc |  |  |
INDEP | --numR2PosSize | -9 |  |
INDEP | --numR2VarSize | -9 |  |
INDEP | --blnClumpInSignal | TRUE |  |
INDEP | --fileGene |  |  |
INDEP | --colGeneChr | Chr |  |
INDEP | --colGenePosStart | Pos1 |  |
INDEP | --colGenePosStop | Pos2 |  |
INDEP | --colGeneName | Gene |  |
INDEP | --fileAnnot |  | annotation file |
INDEP | --strAnnotTag | Annot |  |
INDEP | --colAnnotTag |  |  |
INDEP | --colAnnotChr | Chr |  |
INDEP | --colAnnotPos | Pos |  |
INDEP | --colAnnotCoord |  |  |
INDEP | --numAnnotPosLim | -1 |  |
INDEP | --blnAddIndepInfo | FALSE | logical whether indep columns should be added to data set |
INDEP | --colInMarker |  | Column name of the input marker column.  |
INDEP | --strTag | character | Tag for the function step that will be added to related variables in the REPORT and to related output to ensure unique and easily recognizable file names and REPORT variable names. |
INDEP | --colInGPos |  |  |
INDEP | --numGPosLim | 0.1 |  |