## Background

For more of a in-depth explanation into the inner workings of wordninja, refer to [keredson/wordninja](https://github.com/keredson/wordninja).

This project aims to integrate wordninja into our research project, where we want to use it to correct different xml files with spacing errors, in which large groups of words are clumped together.

**Ex:**
```
<P>AnexperimentallaboratorycoursetoaccompanythecorrespondingOrganicChemistrylecturecourse(CHM211orCHM 212).Studentswillgain
firsthandknowledgeofthepropertiesandgeneralreactivityoforganiccompoundsthroughhandsonexperimentation.InthefirsthalfofCHM213,
standard “wet-chemical”benchorganicchemistrylaboratoryskills,suchas distillation,crystallization,extraction,and chromatographic
methodsofanalysis(amongothers), arelearned.Inthesecond half,theseskillsarereinforcedwithexperimentsdesigned toillustrateand
reinforcelecturetheory,includingsome multistepsynthesisreactions.Hands-ontrainingintheacquisitionandinterpretationusingthose
methodsofinstrumental analysismostpertinenttothestudy oforganicchemistry,(suchasFouriertransforminfraredspectroscopy(FTIR)
andgas chromatography(GC)isalsoprovided.In addition,propermethodsfordocumentingandreportingscientific experimentationare
reinforced.InCHM214studentswillexpandonandreinforcetheirknowledgeofthepropertiesand reactivityoforganiccompoundsbyperforminga
varietyofexperiments,includingseveralmulti-partsynthesisreactions. Additionalinstrumental/spectroscopicmethodsofanalysis
pertinenttothestudyoforganicchemistryarealsointroduced, includingnuclearmagneticresonance(NMR).Threehoursoflaboratoryweekly. 
1 crediteach </P> 
```
Click [here](https://github.com/Romulus-II/SpaceCorrector/blob/master/input/Carlow.xml) to see the full file.

We want to be able to parse through large files, sometimes spanning tens of thousands of lines.

Furthermore, it most be edited to take into account unique course IDs that would normally be split, but are actually correct (Ex: MFF gets split into M FF, even though MFF is the course ID) We want to find a way to read in and split the whole file/line if necessary and find a way to distinguish course IDs as a separate word.
```
Ideally, <LBody>MFF710FraudandForensicsCommunityExperience(2credits) ... would become
<LBody>MFF 710 Fraud and Forensics Community Experience 2 credits ...
```
  