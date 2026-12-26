# The most cited papers of all time, by year and by field

The papers with the most citations in OpenAlex on 26 December 2026: the first 300 of all time, the first 50 of each year from 2015 to 2026, and up to 50 in each of 22 fields.

Cite as: Frontier (2026). *The most cited papers of all time, by year and by field* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25665789

| | Paper | Year | Citations |
|---|---|---|---|
| 1 | Protein measurement with the folin phenol reagent | 1951 | 331,536 |
| 2 | Using thematic analysis in psychology | 2006 | 322,447 |
| 3 | Deep Residual Learning for Image Recognition | 2016 | 299,320 |
| 4 | A Rapid and Sensitive Method for the Quantitation of Microgram Quantities of Protein Utilizing the Principle of Protein-Dye Binding | 1976 | 283,615 |
| 5 | Cleavage of Structural Proteins during the Assembly of the Head of Bacteriophage T4 | 1970 | 263,775 |
| 6 | Generalized Gradient Approximation Made Simple | 1996 | 230,828 |
| 7 | Analysis of Relative Gene Expression Data Using Real-Time Quantitative PCR and the 2−ΔΔCT Method | 2001 | 196,422 |
| 8 | Random Forests | 2001 | 180,718 |
| 9 | The PRISMA 2020 statement: an updated guideline for reporting systematic reviews | 2021 | 176,275 |
| 10 | BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding | 2019 | 162,559 |

Of the first hundred, 46 came out in 2001 or later. "Attention Is All You Need" is number 15. The most cited paper of 2025 is "Qwen3 Technical Report" (22,907), then "DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning" (21,305).

The same lists, read again every week: [the most cited papers](https://frontierresearch.co/most-cited-papers?utm_source=github&utm_medium=dataset&utm_campaign=most-cited).

## The most cited paper of each field

| Field | Paper | Year | Citations |
|---|---|---|---|
| Artificial intelligence | Deep Residual Learning for Image Recognition | 2016 | 299,320 |
| Computer science | Deep Residual Learning for Image Recognition | 2016 | 299,320 |
| Physics | Generalized Gradient Approximation Made Simple | 1996 | 230,828 |
| Chemistry | Electrophoretic transfer of proteins from polyacrylamide gels to nitrocellulose sheets: procedure and some applications | 1979 | 60,064 |
| Materials science | Electric Field Effect in Atomically Thin Carbon Films | 2004 | 75,342 |
| Mathematics | Random Forests | 2001 | 180,718 |
| Statistics | Random Forests | 2001 | 180,718 |
| Engineering | A Closed-form Equation for Predicting the Hydraulic Conductivity of Unsaturated Soils | 1980 | 32,765 |
| Economics | Theory of the firm: Managerial behavior, agency costs and ownership structure | 1976 | 117,399 |
| Business | Firm Resources and Sustained Competitive Advantage | 1991 | 94,920 |
| Psychology | The theory of planned behavior | 1991 | 143,208 |
| Social sciences | Using thematic analysis in psychology | 2006 | 322,447 |
| Medicine | Global Cancer Statistics 2020: GLOBOCAN Estimates of Incidence and Mortality Worldwide for 36 Cancers in 185 Countries | 2021 | 133,417 |
| Biochemistry and genetics | Protein measurement with the folin phenol reagent | 1951 | 331,536 |
| Biology | A Revised Medium for Rapid Growth and Bio Assays with Tobacco Tissue Cultures | 1962 | 78,327 |
| Neuroscience | The assessment and analysis of handedness: The Edinburgh inventory | 1971 | 39,884 |
| Immunology | Cleavage of Structural Proteins during the Assembly of the Head of Bacteriophage T4 | 1970 | 263,775 |
| Environmental science | The Tragedy of the Commons | 1968 | 40,314 |
| Earth science | The ERA5 global reanalysis | 2020 | 40,551 |
| Energy | Electrochemical Photolysis of Water at a Semiconductor Electrode | 1972 | 38,017 |
| Decision sciences | The PRISMA 2020 statement: an updated guideline for reporting systematic reviews | 2021 | 176,275 |
| Pharmacology | AutoDock Vina: Improving the speed and accuracy of docking with a new scoring function, efficient optimization, and multithreading | 2009 | 43,906 |

## Files

- `most-cited-papers-all-time.csv`: the first 300.
- `most-cited-papers-by-year.csv`: the first 50 of each year from 2015 to 2026 (`list_year`).
- `most-cited-papers-by-field.csv`: up to 50 of each field (`list_field`).

Columns: rank, title, first authors (at most three), number of authors, journal or conference, year, citations, field and subfield (OpenAlex), DOI, OpenAlex id.

## How it was made

The 3,000 papers Crossref counts the most citations for, and its 100 most cited of each year since 2015, were each read at OpenAlex, whose count ranks them. Books, datasets and retracted papers are left out. Crossref knows papers with a publisher's DOI; papers on arXiv alone, most of them on AI, were looked up by title and added, so one can be missing. A paper counts for the year of its journal or conference version, so some papers of 2026 had gathered citations as preprints before. A field is OpenAlex's main topic of the paper, which is sometimes not the one its authors would name.

Google Scholar shows higher counts, because it also reads theses and web pages.

## Licence

CC BY 4.0. The OpenAlex data is CC0.
