Early on, this project drew inspiration for the work done building a Biodiversity benchmark for the COPIOUS project documented here: [COPIOUS: A gold standard corpus of named entities towards extracting species occurrence from biodiversity literature](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6351503/) which sought both NER and relation extraction. 

## NER
They used two different approaches: Conditional Random Fields and Bi=directional Long Short Term Memory

## Relation Extraction
Relations: Taxon-Geographical location, Taxon-Habitat, Taxon-Person and Taxon-Temporal expression
They used an unsupervised model [PASMED](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4396593/) with has since been extended by a method that takes into account inter-sentence relationships [Learning Inter-Sentence, Disorder-Centric, Biomedical Relationships from Medical Literature.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7153107/)

# Knowledge Graphs
[This paper uses knowledge graphs to supplement word embeddings for describing photographs](https://openaccess.thecvf.com/content_cvpr_2018/papers/Wang_Zero-Shot_Recognition_via_CVPR_2018_paper.pdf)

"In this paper, we propose to distill both the implicit knowl-edge representations (i.e. word embedding) and explicitrelationships (i.e. knowledge graph) for learning visual clas-sifiers of novel classes. We build a knowledge graph whereeach node corresponds to a semantic category. These nodesare linked via relationship edges. The input to each node ofthe graph is the vector representation (semantic embedding)of each category."


![]( docs/TAXA_methods/TAXA_methods.001.png)


