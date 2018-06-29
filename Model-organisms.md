## Arabidopsis thaliana
Arabidopsis thaliana contains 57 genes, including 3 rRNA genes.<br>
Missing in Arabidopsis are the genes for several tRNAs and ribosomal proteins (Unseld, 1997, https://doi.org/10.1038/ng0197-57 ).
<p>There are three files used for the Arabidopsis;<br>
atha_cds.fa:33 (DNA)<br>
atha_prots.fa:33 (amino acid)<br>
atha_rna.fa:21 (rRNA)<br>
33+21 = 54, meaning we are lacking the three rRNA genes in our cNDA file.

(don't use this file: the file mt_proteins.fa contains 117 proteins)

## Cycas taitungensis 
(modell? i alla fall snyggt mt-genom) <br>
Have 41 protein coding, 3 rRNA and 27 tRNA genes.  

In the supplementary table S1 of (Wenhu et al. 2016) they say they have annotated a new tRNA; trnP-AGG. however it is not to be found on the NCBI page. Therefore I choose not to include it. 

Annotation of Protein-Coding, rRNA, and tRNA Genes

Genome assembly by (Chaw et al. 2008): <br>
Blast was used with e-values smaller than 0.001 were selected. The exact gene and exon boundaries were determined by alignment of homologous genes from available and annotated plant mtDNAs (table 1). Multiple sequence alignments were performed with MAP2 Web service. Alignments of both nucleotide sequences and the translated amino acid sequences of the protein-coding genes were manually inspected. The tRNA genes were annotated using the tRNAscan-SE program (Lowe and Eddy 1997).
Identification of open reading frames (ORFs) was performed with the Web-based NCBI ORF Finder (http://www.ncbi.nlm.nih.gov/projects/gorf/). 

Chaw S-M, Chun-Chieh Shih A. Wang D. Wu Y-W Liu S-M Chou T-Y. 2008. The mitochondrial genome of the gymnosperm Cycas taitungensis contains a novel family of short interspersed elements, Bpu sequences, and abundant RNA editing sites. Mol Biol Evol . 25:603–615. Available at doe: https://doi.org/10.1093/molbev/msn009


## Gingko biloba
Have 41 protein coding, 3 rRNA and 23 tRNA genes

Genome assembly by (Wenhu et al. 2016): <br>
The Cycas and Ginkgo mitogenomes are relatively small, have low substitution rates, and possess numerous genes, introns, and edit sites; we infer that these properties were present in the ancestral seed plant. By contrast, the Welwitschia mitogenome has an expanded size coupled with accelerated substitution rates and extensive loss of these functional features. The Picea genome has expanded further, to more than 4 Mb. With regard to structural evolution, the Cycas and Ginkgo mitogenomes share a remarkable amount of intergenic DNA, which may be related to the limited recombinational activity detected at repeats in Ginkgo. Conversely, the Welwitschia mitogenome shares almost no intergenic DNA with any other seed plant. By conducting the first measurements of rates of DNA turnover in seed plant mitogenomes, we discovered that turnover rates vary by orders of magnitude among species.

![alt txt](https://oup.silverchair-cdn.com/oup/backfile/Content_public/Journal/mbe/33/6/10.1093_molbev_msw024/1/m_msw024f1p.jpeg?Expires=2147483647&Signature=l4qGtAyIBoDzbg9-1DG9CHWbeYkGQoXr9G0dH~IeVAA8AXZ97OcRvik0x5s1bq7V9bn9ljHZVp2XLGZuyZxnO~m9fKUYz~lPJaeKvhlk6c3GrdUDzGhWTQ1pDnNp3Nm8V5BywrW~Hf57XQDButwpAI2WH5bu~r0KLmARdI-1ydoo8L5y8i2h1irtc5KtAraYVqQ2YiWoKdHAZw6RHURHUJtjQSgWhDd4fTOQNNx70B~5XeMaETRaX6zYmxshWGvNSEq1qHr2fNVWZBMyvXJwxj2MwdWg4cC6WfdZt28WDncwNlwmBcEyR6sx4TbG6tC8UySJu3dZ5POghSQPSrlSYA__&Key-Pair-Id=APKAIE5G5CRDK6RD3PGA)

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

Wenhu Guo, Felix Grewe, Weishu Fan, Gregory J. Young, Volker Knoop, Jeffrey D. Palmer, Jeffrey P. Mower; Ginkgo and Welwitschia Mitogenomes Reveal Extreme Contrasts in Gymnosperm Mitochondrial Evolution, Molecular Biology and Evolution, Volume 33, Issue 6, 1 June 2016, Pages 1448–1460, Available form don: https://doi.org/10.1093/molbev/msw024

we decided to not include the rpl10 gene as it only partial.<br>

## Welwitschia mirabilis
Have 29 protein coding, 3 rRNA and 8 tRNA genes

Genome assembly by (Wenhu et al. 2016): <br>

<img src="https://github.com/vildeka/Summer-project/blob/master/species.png?raw=true" />

This tree is based on the chloroplast genomes.
