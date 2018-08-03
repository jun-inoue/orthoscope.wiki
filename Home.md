# ORTHOSCOPE: instruction
This page is an instruction for <a href="https://fish-evol.unit.oist.jp/orthoscope/index.html" target="_blank"”>orthoscope</a>.

---

## Two analyses (mode) of ORTHOSCOPE
![mode](images/mode.jpg)

---

## Query seqences: Inoue et al.
Query seqeunces from genes with known function.

| Actinopterygii | Vertebrata | Deuterostomia | Protostomia |
:---: | :---: | :---: | :---:
| PLCB1* | ALDH1A | Bra | Bra |
| [Queries][t1-1] | [Queries][t1-2] | [Queries][t1-3] | [Queries][t1-4] |
| [Result][t1-5] | [Result][t1-6] | [Result][t1-7] | [Result][t1-8] |

[t1-1]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/ActinopterygianPLCB1.txt.tar.gz
[t1-2]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/VertebrateALDH1A.txt.tar.gz
[t1-3]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/DeuterostomeBra.txt.tar.gz
[t1-4]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/ProtostomeBra.txt.tar.gz
[t1-5]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/ActinopterygianPLCB1.tar.gz
[t1-6]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/VertebrateALDH1A.tar.gz
[t1-7]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/DeuterostomeBra.tar.gz
[t1-8]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/ProtostomeBra.tar.gz  

#         
Query sequence collectoin from assemble database*

1. Download Coregonus lavaretus TSA file ([GFIG00000000.1](https://www.ncbi.nlm.nih.gov/nuccore/GFIG00000000.1)) form NCBI.
2. Translate raw sequences into amino acid and cDNA sequences using [TrandDecoder](https://github.com/TransDecoder/TransDecoder/wiki).
```
    ./TransDecoder.LongOrfs -t GFIG01.1.fsa_nt
```
3. Make blast databases using [BLAST+](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download).
```
    makeblastdb -in longest_orfs.pep -dbtype prot -parse_seqids 
    makeblastdb -in longest_orfs.cds -dbtype nucl -parse_seqids
```
4. BLASTP seaech against amino acid database.
```
blastp -query query.txt -db longest_orfs.pep -num_alignments 10 -evalue 1e-12 -out 010_out.txt
```
5. Retrieve blast top hit sequences from cDNA file using seq id.
```
blastdbcmd -db longest_orfs.cds -dbtype nucl -entry_batch queryIDs.txt -out 020_out.txt
```
---
## Query seqences: example

|   | Actinopterygii | Vertebrata | Deuterostomia | Protostomia |
| :---: | :---: | :---: | :---: | :---:
| Bra | [3queries.txt][t2-1] | [6queries.txt][t2-2] | [6queries.txt][t2-3] | [3queries.txt][t2-4] |
| Actin | [4queries.txt][t2-5] | [4querist.txt][t2-6] | [7queries.txt][t2-7] | [9queries.txt][t2-8] |
| MHC | [4queries.txt][t2-9] | [10queries.txt][t2-10] | [6queries.txt][t2-11] | [2queries.txt][t2-12] |

[t2-1]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Actinopterygii_Bra3queries.txt.tar.gz
[t2-2]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Vertebrata_Bra6queries.txt.tar.gz
[t2-3]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Deuterostomia_Bra6queries.txt.tar.gz
[t2-4]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Protostomia_Bra3queries.txt.tar.gz
[t2-5]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Actinopterygii_Actin_4queries.txt.tar.gz
[t2-6]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Vertebrate_Actin_4queries.txt.tar.gz
[t2-7]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Deuterostomia_Actin_7queries.txt.tar.gz
[t2-8]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Protostomia_Actin_9queries.txt.tar.gz
[t2-9]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Actinopterygii_MHC_4queries.txt.tar.gz
[t2-10]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Vertebrate_MHC_10queries.txt.tar.gz
[t2-11]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Deuterostomia_MHC6spp.txt.tar.gz
[t2-12]:https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/Protostomia_MHC.txt.tar.gz

<br />

---
## Analysis group
![analisis group](images/analysisGroup.jpg)

---
## Upload files
Contents

![file format](images/UplodFile.jpg)

Case 1: Query seqeunce is present in ORTHOSCOPE database

![registered sequence search](images/example1.jpg)

Case 2: Query seqeunce is not present in ORTHOSCOPE database

![unregistered sequence search](images/yourOwnSequence.jpg)

---
## Species tree hypothesis

[species tree](https://github.com/jun-inoue/orthoscope/tree/master/tarfiles/SpeciesTreeHypothesis.tre.tar.gz)

The tree file can be modifed using [TreeGraph2](http://treegraph.bioinfweb.info/).

![treegraph2](images/treeGraph2.jpg)

---
## Sequence collection
![sequence collection](images/BlastEvalue.jpg)

---
## Alignment
![sequence alignment](images/Aligned-site_rate.jpg)

---
## Tree search
Dataset

![codon mode](images/dataset.jpg)

<br />
Rearrangement BS value threshold 

![branch rearrangement](images/rearrangeBS.jpg)

NJ analysis is conducted using the software package [Ape](https://cran.r-project.org/web/packages/ape/ape.pdf) in R (cDNA) and [FastME](http://www.atgc-montpellier.fr/fastme/) (amino acid). Rearrangement analysis is done using a method implemented in [NOTUNG](http://www.cs.cmu.edu/~durand/Notung/).

---
## Tree estimation using identified orthologs
Mac only
1. Select only orthologs and save 010_candidates_nucl.txt file

![query sequences](images/treeSearchWithOrthologs.jpg)

2. Decompress 100_2ndTree.tar.gz file
3. cd into 100_2ndTree file
4. Run the pipeline
```
./100_estimate2ndTree.py
```
5. ML tree is saved is 200_RAxMLtree_Exc3rd.pdf.

![ML tree](images/200_RAxMLtree_Exc3rd.jpg)

---
## Supported browsers
Chrome | Firefox | Safari | IE
:---: | :---: | :---: | :---:
Supported | Supported | 11.0 or later | Not supported

---
## History
10 July 2018 	Version 1.0.

---
## Citation
Inoue J. and Satoh N. ORTHOSCOPE: an automatic web tool of analytical pipeline for ortholog identification using a species tree. in prep.

---
Previous versions: 

Email: [_jun.inoue_ AT _oist.jp_](http://www.geocities.jp/ancientfishtree/index_eng.html)