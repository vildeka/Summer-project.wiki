# Wednesday 13.06.2018
- through explanation of the project with Lars
- set up of computer

nyttige shortcuts:
cmd + C/V/X/A/Z gir standar shortcuts<br>
alt + ¨ gir tilde ~<br>
Alt + Shift 8/9 gir {/}
cmd + shift + tab gir rask skifting mellom åpne applikasjoner<br>
fn + backspace gir delete funksjon<br>
shift + alt + 7 gives backward slash (\)<br>
cmd + N gives new file in atom but not saved <br>
ctrl + 0 gives helps choose folder then press a and give name of new file<br>
cmd + shift + 7 comments out full blocks of code<br>
echo "seq" | tr "[ATGCatgc]" "[TACGtacg]" | rev gives reverse complement of seq

# Thursday 14.06.2018
- getting familiar with the directory and the files
- reading the article of William Stafford Noble on organisation (https://doi.org/10.1371/journal.pcbi.1000424)
- creating wiki pages on GitHub 

future tasks:
- runn all the exonerate alignments anew with Arabidopsis
- consider starting a new clean directory based on the tips from Noble?

scripts to look at:<br>
(path: /Users/vilde/Documents/conifer_mt/exonerate_annotation/)<br>
parse_exo.py<br>
make_gene_sets.py<br>
run_gene_count.sh<br>
run_get_count.sh<br>
run_parsing.sh

usefull UNIX utilities:
mv - move <br>
cp - copy <br>
cat - prints the file to screen<br>
grep - search function <br>
sed and awk - are text processors. awk is an entire language built around CSV-files
`grep -c ">" atha_*.fa` (counts numbers of headers in a file)<br>
`sed -i 's/cat/dog/' file.txt`(this will replace any occurrence of the characters 'cat' by 'dog')

# Friday 15.06.2018
- redoing the exonerate alignments
- looking at the `parse_exo.py script`. It uses the two modules argparse and re, which I am unfamiliar with.
- reading up on argparse and re module (taking some time)
- trying to comment the `parse_exo.py`, according to PEP 257 

future tasks:
- finnish the commenting of parse_exo.py`
- 

Notes on exonerate:<br>
`exonerate --showalignment --model ../query(model) ../contigs`<br>
`exonerate --showalignment --model protein2genome ../models_mt/atha_cds.fa ../classified_contigs/abie.positive_contigs.all.fa`

models tried: 
est2genome<br>
protein2genome<br>
coding2genome<br>

**est2genome**<br>
requires DNA query<br>
Allow introns to be placed in the alignment, allowing exons on the genomic sequence to align to the query.
```
Query: cox2|gi|P93285 Len: 783 Protein: NP_085487.1 cytochrome c oxidase subunit 2
383 : CTTATGAGTATTCTGACTATAACAGTTCCGATGAGCAGTCACTCACTTTTGACAGTTATA :   442
         ||||||||||||| |||||||||||||||||||| |||||||  ||||||||||||||||
17492 : CTTATGAGTATTCAGACTATAACAGTTCCGATGAACAGTCACCAACTTTTGACAGTTATA : 17551
```

**protein2genome**<br>
requires protein query<br>
NOTE, is the cdna translated back to mRNA or is it the original mRNA data?
```
Query: cox2|gi|P93285 Len: 260 Protein: NP_085487.1 cytochrome c oxidase subunit 2
127 : ArgThrTyrGluTyrSerAspTyrAsnSerSerAspGluGlnSerLeuThrPheAspSer :   146
         !:! !!|||||||||||||||||||||||||||||||||||||||! !||||||||||||
         GlnProTyrGluTyrSerAspTyrAsnSerSerAspGluGlnSerProThrPheAspSer
17488 : CAACCTTATGAGTATTCAGACTATAACAGTTCCGATGAACAGTCACCAACTTTTGACAGT : 17545
```
**coding2genome**<br>
requires DNA query<br>
Aligns two DNA sequences by translated of both the query and target in all 6 reading frames, while allowing for gaps and frameshifts. Assumes that the whole sequence is coding.
```
Query: cox2|gi|P93285 Len: 783 Protein: NP_085487.1 cytochrome c oxidase subunit 2
379 : CGGACTTATGAGTATTCTGACTATAACAGTTCCGATGAGCAGTCACTCACTTTTGACAGT :   436
         ArgThrTyrGluTyrSerAspTyrAsnSerSerAspGluGlnSerLeuThrPheAspSer
         !:: !!|||||||||||+||||||||||||||||||||+||||||!  ||||||||||||
         GlnProTyrGluTyrSerAspTyrAsnSerSerAspGluGlnSerProThrPheAspSer
17488 : CAACCTTATGAGTATTCAGACTATAACAGTTCCGATGAACAGTCACCAACTTTTGACAGT : 17545
```

In the final bash script `run_exonerate.sh`, Lars has chosen to use the protein2genome model for the mRNA genes and est2genome model for the rRNA genes. I'm not sure why he landed on this. One guess for the mRNA genes would be that protein is more concerned and thus better to use to search for homology. If the mRNA is from the actual data then it should be no need to translate it. 

**vulgar format**<br>
`vulgar: name|gi|Q04614 query_cord query_cord . contig_nr targe_cord target_cord - 345 M query_len(aa) target_len(DNA)`<br>
`vulgar: nad4L|gi|Q04614 0 100 . contig_1735 12804 12504 - 345 M 100 300`<br>
`+`indicates forward<br>
`-`indicates reverse<br>
I don't know what 345 is indicating. I think it lacks the information of the length of the whole protein. 


**score tresholds**<br>
--percentage<br>
--bestn<br>

--percent with 70 as value. This sets a threshold giving only matches that have a score higher than 70% of the best possible score between query and hit.<br>
--bestn with value 1 reports only the best hit for each query

# Monday 18.06.2018
- running the `parse_exo.py`script

procedure for running `parse_exo.py`:
- run `python3 parse_exo.py -e abie_by_atha_prots.exo > abie_atha_prots_hits`
- run `grep -c '^\S' abie_atha_prots_hits` this checks how many genes has hits. if it returns 33 it means all of the protein genes has hits

**Running `parse_exo.py`**
```
usage: parse_exo.py [-h] [-c] [-e] [-f F] [-r R]
                    exoneratefiles [exoneratefiles ...]

positional arguments:
  exoneratefiles  Output files from Exonerate, containing explicit alignments
optional arguments:
  -h, --help      show this help message and exit
  -c              Just print query coordinates to output
  -e              Find sequences to edit manually
  -f F            Name of output file for editable JSON file with gene set
                  data.
  -r R            File containing known "accessions" to ignore.
```
**-c flag**<br>
command: `python3 parse_exo.py -c *_prots.exo`<br>
output format:
```
query gene name:              query hit coordinates
abie_by_atha_prots orf25          2   184
abie_by_atha_prots rps4         221   361
abie_by_atha_prots rps4          12   228
```

**-e flag**<br>
command: `python3 parse_exo.py -e abie_by_atha_prots.exo > abie_atha_prots_hits`<br>
output format:
```
gene name:              contig_nr               target coordinates  query coordinates                              
cox3
   abie_by_atha_prots   contig_5654                   424,  1219     0,265   abie_by_atha_prots_0_265
   abie_by_atha_prots   contig_2065                 19612, 19678     0, 22   abie_by_atha_prots_0_22
```
It also creates separate files for each gene containing the contig sequence that matched with query for that gene. the file is named by the gene e.g `cox3`: 

```
>abie_by_atha_prots_0_265 contig_5654 (424, 1219) cox3
ATGGTTTCATCTCAGAGGCATTCTTATCACTTGGTAGATCCAAGTCCATGGCCTATTTCGGGTTCACTCGGAGCTTTGGCAACCACCGTTGGAGGTGTTATGTACATGCACTCATTTACAGGGGGTGCAACACTCCTCAGTTTGGGCTCGATATTCATCCCATATACCATGTTCGTACGGTGGCGCGATGTTATACGTGAATCCACGTTGGAGGGACATCATACCAAAGTCGTACAATTAGGACCTCGATATGGTTTTATTCCGTCCATCGTATCGGAGGTCATGTTCCTCTTCGCTCTTCCTCGGGCTTCTTTTCATTCTCCTTCGGCACCTGCGGTAGAGATCGGAGGTATCCGGCCCCCCAAAGGGATTGGGGTTTCAAATCCTTGGGAAATCCCTTTTCTTAATACCCCTATTCCCCTTCCATCCGGAGCTGCCGTAACTTGGGCTCATCATGCTATACTCGCGGGGAAAGAGCAACAAGCAGTTTACGCTTCAGTAGCCACCGTTTCACTGGCTCTAGTATTCACTGGGTTCCAAGGAATGGAGCATTATCAAGCACCTCCCACTGTCTCGGATGGTATTCATGGTTCTACCTTTCCCTCAGCAACCGGGTTTCATGGTTTTCATGTGATTATAGGTACTATTTCCCCAATCATACGTGGTATTCGCCAATATCTGGGTCATTTGACCAAGGAGCATCACGTTGGCTTTGAAGCAGCTGCATGGTACCGGCATTCCGTAGACGTGGTTCGGTCATTCCCATTTGTCCCTATCTATTGGTGGGGAGGTCTA
>abie_by_atha_prots_0_22 contig_2065 (19612, 19678) cox3
TTGGTTTAATCTCAGAGGCATTCTTATCACTTGGTAGATCCAAGTCCATGGCCTATTTCGAATTCA
```

**-r flag**<br>
file with genes to be ignored are to be found in<br>
path: /Users/vilde/Documents/conifer_mt/exonerate_annotation/gene_sets/to_ignore.txt<br>
It is optional to use when creating the JSON format file. it contains all the name of the genes that are considered to be junk hits. 

**-f flag**<br>
command: `python3 parse_exo.py abie_by_atha_prots.exo -f abie_atha_JSON`<br>
output:<br>
```
{
"orfB" : [
	["abie_by_atha_prots_0_157", 0, 471]
], 
"cob" : [
	["abie_by_atha_prots_0_388", 0, 1164]
], 
"ccb382" : [
	["abie_by_atha_prots_1_149", 0, 453],
	["abie_by_atha_prots_193_374", 0, 519]
], 
}
```
# Tuesday 19.06.2018
- figure out workflow for manual editing

to do:
- look for the 3 rRNA genes for Arabidopsis
- loo for documentation on the number of gene for the other model organisms 

**work flow**
- run parse_exo.py -e with all of the species and models at the same time
- there are two directories with gene sets (flag -f) which of these to use?
- look at one gene at a time for all of the species and models. this makes more sense as it is easier to judge which genes to discard and to keep based on the data from all of the models. 
- look at the -e flag files and compare the sequences with the exonerate files to be found in the folder called result_exonerate 

# Wednesday 20.06.2018
- went through the model organisms to find the number of genes, see wiki page called Model organisms 
- checking for missing genes in the files for the model organisms 

to do:
- identify missing genes and include them in the files

```
130-229-15-243-dhcp:models_mt vilde$ grep -c ">" gbil_*.fa
gbil_cds.fa:40
gbil_prots.fa:40
gbil_rna.fa:23
130-229-15-243-dhcp:models_mt vilde$ grep -c ">" wmir_*.fa
wmir_cds.fa:29
wmir_prots.fa:29
wmir_rna.fa:8
130-229-15-243-dhcp:models_mt vilde$ grep -c ">" ctai_*.fa
ctai_cds.fa:39
ctai_prots.fa:39
ctai_rna.fa:26
```
This shows that the files for the Ginkgo is missing one protein coding gene and Cycas is missing two protein coding genes and one tRNA gene. This is in addition to the lack of rRNA genes for all of the model organisms.<br>
Cycas missing: nad2, nad5, trnP-AGG (previously not annotated)<br>
Ginkgo missing: rpl10 (only exist in partial)

- Because rpl10 only is partial, we decided to leave it out. 
- The trnP-AGG was also left out as it was not to be found at the NCBI page for the Cycas mt-genome. 
- For Cycas, it turned out that Lars had been using an older genome from 2008. I found the two missing genes in a article form from 2016. 
Old: https://www.ncbi.nlm.nih.gov/nuccore/166895601<br>
new: https://www.ncbi.nlm.nih.gov/nuccore/AP009381.1
```
Table 1.
General Features of Gymnosperm Mitogenomes.
 	               Cycas 	        Ginkgo 	        Welwitschia
Accession 	       AP009381 	KM672373 	KT313400 
Size (bp) 	        414,903 	346,544 	978,846 
GC% 	                46.9 	        50.4 	        53.0 
Genes 	                71 	        67 	        40 
  tRNAs 	        27 	        23 	        8 
  rRNAs 	        3 	        3 	        3 
  Protein coding 	41 	        41 	        29 
Introns 	        26 	        25 	        10 
Predicted edit sites 	1,214 	        1,306 	        226
```
source:
Wenhu Guo, Felix Grewe, Weishu Fan, Gregory J. Young, Volker Knoop, Jeffrey D. Palmer, Jeffrey P. Mower; Ginkgo and Welwitschia Mitogenomes Reveal Extreme Contrasts in Gymnosperm Mitochondrial Evolution, Molecular Biology and Evolution, Volume 33, Issue 6, 1 June 2016, Pages 1448–1460, Available form don: https://doi.org/10.1093/molbev/msw024

# Thursday 21.06.2018
- I spent the whole day trying to sort the output from run_exonerate -e
- I posted my first ever question on stack overflow :)

# Monday 25.06.2018
- workflow

**workflow**
1. I re-run the parse_exo.py -e with each species separately against all the model organism:<br>
command:<br>
   ```
   python3 parse_exo.py -e ../results_exonerate/pine_by_atha_prots.exo ../results_exonerate/pine_by_ctai_prots.exo ../results_exonerate/pine_by_gbil_prots.exo ../results_exonerate/pine_by_wmir_prots.exo  > 0_pine_by_models_prots
   ```
   I created the small script called `command.py`to replace the species name. I might want to make this into a bash that can execute all of the files at the same time.<br>

   path: /Users/vilde/Documents/conifer_mt/gene_sets_-e/
   ```
   0_abie_by_models_prots
   0_gnet_by_models_prots
   0_juni_by_models_prots
   0_pice_by_models_prots
   0_pine_by_models_prots
   0_taxu_by_models_prots
   0_pgla_by_models_prots
   0_ptae_by_models_prots
   ```
   The `0_`is just to keep them as the first files listed in the folder.

2. I concatenated the file to a big file called `all_species_by_models_prots`<br>
command:<br> 
   ```
   cat 0_abie_by_models_prots 0_gnet_by_models_prots 0_juni_by_models_prots 0_pice_by_models_prots 0_pine_by_models_prots 0_taxu_by_models_prots 0_pgla_by_models_prots 0_ptae_by_models_prots > all_species_by_models_prots
   ```

3. I run the the -e flag with all species and all models at the same time, to get the gene files to contain hits from all species
   command: 
   ```
   python3 parse_exo.py -e ../results_exonerate/abie_by_atha_prots.exo ../results_exonerate/gnet_by_atha_prots.exo ../results_exonerate/juni_by_atha_prots.exo ../results_exonerate/pice_by_atha_prots.exo ../results_exonerate/pine_by_atha_prots.exo ../results_exonerate/taxu_by_atha_prots.exo ../results_exonerate/abie_by_ctai_prots.exo ../results_exonerate/gnet_by_ctai_prots.exo ../results_exonerate/juni_by_ctai_prots.exo ../results_exonerate/pice_by_ctai_prots.exo ../results_exonerate/pine_by_ctai_prots.exo ../results_exonerate/taxu_by_ctai_prots.exo ../results_exonerate/abie_by_gbil_prots.exo ../results_exonerate/gnet_by_gbil_prots.exo ../results_exonerate/juni_by_gbil_prots.exo ../results_exonerate/pice_by_gbil_prots.exo ../results_exonerate/pine_by_gbil_prots.exo ../results_exonerate/taxu_by_gbil_prots.exo ../results_exonerate/abie_by_wmir_prots.exo ../results_exonerate/gnet_by_wmir_prots.exo ../results_exonerate/juni_by_wmir_prots.exo ../results_exonerate/pice_by_wmir_prots.exo ../results_exonerate/pine_by_wmir_prots.exo ../results_exonerate/taxu_by_wmir_prots.exo ../results_exonerate/pgla_by_atha_prots.exo ../results_exonerate/pgla_by_ctai_prots.exo ../results_exonerate/pgla_by_gbil_prots.exo ../results_exonerate/pgla_by_wmir_prots.exo ../results_exonerate/ptae_by_atha_prots.exo ../results_exonerate/ptae_by_ctai_prots.exo ../results_exonerate/ptae_by_gbil_prots.exo ../results_exonerate/ptae_by_wmir_prots.exo > 0_all_prots_hits
   ```

4. After waisting one and a half day on this, I asked stack overflow and got a code to sort the file by gene names:<br>
   command: 
   ```
   awk -v RS= '{gsub(/\n/,"#")} 1' all_species_by_models_prots | sort | awk '{gsub(/#/,"\n")} 1' > sorted_all_species_by_models_prots
   ```
5. Then I transferred the file into excel for better visualisation.<br>
path: `/Users/vilde/Documents/run_exonerate -e.xlsx` 

# Thursday 26.06.2018
- I looked at the missing genes and included them. See earlier post Wednesday 20.06.2018

to do:
- still have to get the rRNA genes

# Wednesday 27.06.2018
- I had to run all the exonerate files again to include the two new genes for Cycas
- started annotating the genes

genes to ignore:
ND2
ND5

anomalies in exonerate results (what to look for):
examples:<br>
```
Indel in query:
Ile<-><-><->AsnSerArgAlaThrSerGluSerGluThrMetTyrCysValTyrValAl :  208
!             !!:!!:!!.!.!!..!...:!!:!!..!:!!|||||||||||||||||
ThrPheIleSerAlaAsnLysGlyAlaAspSerAlaLysValLeuTyrCysValTyrValAl
ACGTTTATTAGCGCCAACAAGGGGGCGGATAGTGCCAAAGTACTGTATTGCGTATATGTCGC : 2518

Indel in target:
LeuGlnAsnLeuAlaArgHisThrAlaGluGluAlaSerSerSerSerAlaLeuTyrCysVa :  217
! !  !  !:!!::!  !:!!      :!!! !|||..!|||:!!!.!!.!|||||||||||
ArgThrPheIleSerAlaAsn------LysGlyAlaAspSerAlaLysValLeuTyrCysVa
CGTACGTTTATTAGCGCCAAC------AAGGGGGCGGATAGTGCCAAAGTACTGTATTGCGT : 2527


Leu<-><->Lys
:!!      |||
IleLeuAspLys
ATTCTGGACAAAG
```
# Friday 29.06.2018
there are 56 genes total between the four model organisms. 

# Monday 2.07.2018
- I annotated the three first genes, ND2, ND5 and atp1
- I started to create a script called `create_gene_sets.py` more or less equivalent to the script Lars started to make called `make_gene_sets.py`. I wanted to create my own script that I could better understand and more easily work with. 

# Thuseday 3.07.2018
- I continued to work on the `make_gene_sets.py`. so fare I have managed to create a dictionary 
```
{'ND2_abie': ['9618 11661', '5874 2217', '770 959'], 'ND2_gnet': ['2303 3878', '1585 1420', '2094 1497', '1085 1274'], 'ND2_juni': ['322 868', '3593 1095', '23950 23770'], 'ND2_pgla': ['142204 144201', '1199782 1199038', '529324 529134'], 'ND2_pice': ['xxx', '28729 28828', 'xxx', '10700 10511'], 'ND2_pine': ['26 182', '6 396', '231 0', '991 571', '664 523', '751 940'], 'ND2_ptae': ['76799 24964', '55221 55410'], 'ND2': ['848 1154', '466 3565', '12605 12794'], 'ND5_abie': ['18661 21086', '15704 17155'], 'ND5_gnet': ['1540 4599', '3970 2705'], 'ND5_juni': ['231 0', '1569 2793', '10749 11145', '28406 28283'], 'ND5_pgla': ['58760 148840', '61471 61867', '31023 29701'], 'ND5_pice': ['52857 55289', '8477 7107'], 'ND5_pine': ['xxx', '2623 1254'], 'ND5_ptae': ['52416 55049', '79756 202596'], 'ND5_taxu': ['5148 7901', '473 1796']}
```
- I made a small adjustment to `parse_exo.py` -e flag. The only difference is that now the gene name also contains the species name. The output looks like this:
```
ND2_abie
   abie_by_ctai_prots   contig_1280                        9618, 11661     0,182   abie_by_ctai_prots_0_182
   abie_by_ctai_prots   contig_6628                        5874,  2217   182,429   abie_by_ctai_prots_182_429
   abie_by_ctai_prots   contig_9528                         770,   959   427,490   abie_by_ctai_prots_427_490
ND2_gnet
   gnet_by_ctai_prots   contig_24062                       2303,  3878     0,182   gnet_by_ctai_prots_0_182
   gnet_by_ctai_prots   contig_132192                      1585,  1420   182,237   gnet_by_ctai_prots_182_237
   gnet_by_ctai_prots   contig_25594                       2094,  1497   229,429   gnet_by_ctai_prots_229_429
   gnet_by_ctai_prots   contig_3862                        1085,  1274   427,490   gnet_by_ctai_prots_427_490
```
- I think I need to create a nested dictionary on the form of: 
```
{ND2_abie: {abie_by_ctai_prots_0_182: ['9618 11661'], abie_by_ctai_prots_182_429: ['5874 2217'], abie_by_ctai_prots_427_490: ['770 959']}, ND2_gnet: {gnet_by_ctai_prots_0_182: ['2303 3878'], gnet_by_ctai_prots_182_237: ['1585 1420'], gnet_by_ctai_prots_229_429: ['2094 1497'], gnet_by_ctai_prots_427_490: ['1085 1274']}}
```
not 100% sure this is the best solution or a solution at all. Or how to get there. 

# Friday 6.07.2018
- Im almost finished with the script `create_gene_sets.py`. It only lacks the ability to write out the resulting fastas into separate files per gene. 

# Monday 9.07.2018
- I decided to not use any more time on the script. in stead of solving the problem of the script creating separate output files for each gene. I only run it for one gene at a time. 

# Tuesday 17.07.2018
the previous days I have just been doing the work flow described below. 
- I found a problem with the genes ccmFc and ccmFn, in gbil, c and n is in small letters while ctai and wmir have the name with capital letter. this has created a problem with the gene sets. The gbil file has overwritten the file with the sequences from ctai and wmir. I have to change the name to be consistent, and then run the script run_exo.py again.

**work flow annotation**
1. I open a new atom window for each of the 8 species we are looking at. In each window I open the exonerate results for this species e.g `abie_by_gbil_prots`. One tab for each of the 4 model organisms used.
2. I go into the excel work sheet called `gene_len.xlsx`you can find it in path: /Users/vilde/Documents. For the current gene I am looking at, I fill in the length of the gene in each model organism in this worksheet. I find the gene length by looking at the exonerate results open in the atom window. 
3. I go into the excel work sheet called `run_exonerate -e.xlsx`. Here I calculate the length of the hits for both query (aa) and match (nucleotides). They are in the green columns.  
4. I chose the contigs for each species based on coverage with model and quality of alignment (tabs in atom). The contigs chosen are then coloured in orange. 
5. I open the file `sorted_all_species_by_models_prots` (path: /Users/vilde/Documents/conifer_mt/gene_sets_-e). I remove the contigs not to be used and rearrange the ones to be used in the right order. 
6. I copy the all the part involving the one gene I'm annotating and paste it into the file called `gene_in.txt`, replacing the gene already there. 
7. I run the script `create_gene_sets.py`, and write the result to a file named by the gene <br> Command: python3 create_gene_sets.py gene_in.txt > ccmFc.fa
8. I open the created file and copy the content into Jalview. I do a Clustal MSA with default settings. I look at the starting position if it starts with ATG and if they are of approximately same length. 

<img src="https://github.com/vildeka/Summer-project/blob/master/work_flow.png?raw=true" />

# Monday 20.08.2018
- implementing the use of MACSE alignment program</br>
- implementing Lars's program alv to display MSA </br>

The MACSE is used because it is accounting for frameshifts and stop codons without disrupting the underlying codon structure.<br>
**Stop codons** are marked with (*) stars in amino acid sequences.<br>
**Frameshifts** inferred by MACSE are marked with (!) exclamation marks.<br>
source: <br>
http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0022594
https://bioweb.supagro.inra.fr/macse/index.php?menu=releases </p>

The alv program can be found her:<br>
https://github.com/arvestad/alv</p>

The bash script `make_alignments.sh` was provided by Lars. It creates MSA files of all the files in the folder results_annotated_genes.<br> It creates two files for each gene `*fa.pep.aln` and `*fa.nt.aln`. One with translated peptides and one with the nucleotides. </p>
path: /Users/vilde/Downloads/results_annotated_genes/make_alignments.sh<br>
command: 
```
$ sh make_alignments.sh
```
I modified it so that I could also run it on single gene files at a time.<br>

The alignments files can be visualised in the terminal with the alv program.<br>
command: 
```
$ alv rps19.fa.nt.aln
```