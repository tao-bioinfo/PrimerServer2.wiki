# Requirements
Any modern web browser, such as Mozilla Firefox, Google Chrome, Safari or Microsoft Edge. Use as latest version as possible :exclamation:

# Three Modules
PrimerServer contains three modules that can be easily switched by the navigation tabs:
![](https://github.com/billzt/wiki/blob/main/primerserver2/img/three_modes.jpg)
* Full (Design and Check): In this mode, it accepts target regions or target sequences (called `query`) defined by users, designs primers from these regions, and searches user defined databases (called `templates`) to defined primer specificities.
* Design Only: In this mode, it just designs primers and doesn't conduct specificity check. This is usually used in **NGS target sequencing** panels where primer specificity is not so necessary as in legacy PCR.
* Check Only: In this mode, it accepts a set of user defined primer sequences (called `query`) and check their specificity against certain databases  (called `templates`). This is usually used if users **already have some primer sequences** from literatures or colleagues. 

Beside, there's a tab called "Visualize" where you can upload the JSON output from [CLI](https://github.com/billzt/PrimerServer2/wiki/For-Users:-CLI#json-format).

> By default, the module "Full (Design and Check)" would be shown in the first visit. Your browser would remember your last used module and apply it automatically in the next visit.

# Full (Design and Check)
## Test
In the demo server, you can do a simple test using the example database to understand the usage. 
> In the example database, there are [two sequences](https://github.com/billzt/PrimerServer2/blob/master/tests/example.fa). They are from fragments of the D05 and A12 chromosome of the _Gossypium hirsutum_ reference genome (NAU v1.1) with high similarity.

## Select your templates (Databases)
The menu can be selected in multiple (although in many situations single selection is enough). Be aware of the order of your selection. The first selection would be marked a star in the right column called "Selected Templates". 

In the following figure, two databases were selected. In the right column called "Selected Templates", the first selected database "Example Database" was marked a star indicating **it is a primary database on which specificity would be based**. The other is secondary database.
![](https://github.com/billzt/wiki/blob/main/primerserver2/img/select_db.jpg)

## Input
Input formats are described in the [CLI](https://github.com/billzt/PrimerServer2/wiki/For-Users:-CLI#query-file-formats) wiki.

![](https://github.com/billzt/wiki/blob/main/primerserver2/img/input.jpg)

## Parameter: Design
### Region Type :exclamation:
1) Target Region (Default): This corresponds to the `SEQUENCE_TARGET` tag in Primer3. In this category, users would define a small target region (for example: SNP, INDEL or target exon/gene) and all primer pairs must flank it. Possible usage: sequencing specific sites such as INDELs, SNPs or target gene fragments. An example result:
![](https://raw.githubusercontent.com/billzt/figure/master/PrimerServer-UI-typeA.png)
2) Include Region: This corresponds to the `SEQUENCE_INCLUDED_REGION` tag in Primer3. In this category, users would define a large region (usually the whole template) and all primer pairs are picked within this region. Possible usage: quantifying specific products such as qRT-PCR. An example result:
![](https://raw.githubusercontent.com/billzt/figure/master/PrimerServer-UI-typeB.png)
3) Force 3' End: This corresponds to the `SEQUENCE_FORCE_LEFT_END` and `SEQUENCE_FORCE_RIGHT_END` tag in Primer3. In this situation, users would define a single-base position and all left or right primers are forced to place their 3' ends to this position. Possible usage: genotyping for SNP sites. An example result:
![](https://raw.githubusercontent.com/billzt/figure/master/PrimerServer-UI-typeC.png)

### Product Size (bp)
Carefully setting your product size range. They would be applied to all of the sites. If you want to give different size ranges to different sites, it is better to set them in the Input Sites.

### No. Primers To Detect
**Increase this if you want to find as many primers as possible** (with longer running time), otherwise the default value is OK.

## Parameter: Check Specificity
### Checking Amplicon Size (bp)
Default: 50bp~2000bp, meaning only amplicons within this range would be reported. **Adjust this according to your experiment**.

### Min. Tm Difference
Default: 20°C lower. It means off-target binding primers within this range would be reported. For example, if the Tm value for a primer is 60°C, when it binds to other off-target regions, there would be lower Tm values due to mismatches and PrimerServer would report off-target bindings within Tm ranges 40°C~60°C. If no off-target bindings bindings were found in this range, this primer will be regarded as specific. **Decrease this if you want to find as many primers as possible**

### Filter with 3' End Validation
Default: Off. If turned on, primer pairs having at least one mismatch at the 3 end position with templates would not be considered to produce off-target amplicon, even if their melting temperatures are high. **Turn on this if you want to find as many primers as possible**

## Run
A progress window indicating the BLAST process (the main time-consuming process) would be shown when running the app. Users can click button to stop the process if they feel it too long to finish. 
![](https://github.com/billzt/wiki/blob/main/primerserver2/img/progress.jpg)

## Result
### View Results
Each site is listed in a collapsible panel. By default, the first panel is expanded and the others are collapsed. Users can expand the panel to see the obtained primers for each site. If a site contains unique primers, a tick is marked in the panel title. 
![](https://github.com/billzt/wiki/blob/main/primerserver2/img/result_site.jpg)


When expanding each site, it includes two parts: an interactive graph indicating positions of the target region and its primers; and a list showing all the primers. Primers are sorted and ranked by the number of their possible PCR amplicons and then by the penalty score from Primer3. 
![](https://github.com/billzt/wiki/blob/main/primerserver2/img/result_primer_svg.jpg)
![](https://github.com/billzt/wiki/blob/main/primerserver2/img/result_primer_list.jpg)

### Download Results
There are two download options: Table (TSV) and JSON. Contents are described in the [CLI wiki](https://github.com/billzt/PrimerServer2/wiki/For-Users:-CLI#output).
(1) 
![](https://github.com/billzt/wiki/blob/main/primerserver2/img/result_download.jpg)

# Visualize Again
You can turn to the Visualize Tab, and upload the JSON file (either from previous web running or from CLI running)

# Design Only

# Check Only


