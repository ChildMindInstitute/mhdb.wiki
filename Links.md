### Table of Contents

* [Example of MHDB](#example-of-mhdb)
* [Linked data](#linked-data)
  * [learn](#learn)
  * [multi-purpose](#multi-purpose)
  * [query](#query)
  * [rdf tools](#rdf-tools)
  * [rdf online](#rdf-online)
  * [vocabularies](#vocabularies)
  * [ontologies and reasoners](#ontologies-and-reasoners)
  * [graph analysis](#graph-analysis)
  * [linked data interfaces](#linked-data-interfaces)
* [Natural Language Processing](#natural-language-processing)
* [Probabilistic Programming](#probabilistic-programming)
* [Text-based adventure games](#text-based-adventure-games)
* [Cognitive Atlas](#cognitive-atlas)
* [Child Mind Institute's Symptom checker](#symptom-checker)

### Example of MHDB
  - [Preview mhdb so far](http://54.210.58.138:7200)
  - [Example visual graph](http://54.210.58.138:7200/graphs-visualizations?saved=a5441e0e70924d7f9d5a5f03ec51aafe)
  - [Toy queries](https://github.com/ChildMindInstitute/mhdb-survey-website/issues/1)

### Linked data

#### learn
  - [Zotero public library](https://www.zotero.org/groups/2461213/linked-data)
  - [EUCLID](http://www.euclid-project.eu/index.html): EdUcational Curriculum for the usage of LInked Data
  - [Linked Data Patterns](http://patterns.dataincubator.org/book/)
  - [Linked Data - Connect Distributed Data across the Web](http://linkeddata.org/)
  - [How to Publish Linked Data on the Web](http://wifo5-03.informatik.uni-mannheim.de/bizer/pub/LinkedDataTutorial/)
  - [Best Practice Recipes for Publishing RDF Vocabularies](https://www.w3.org/TR/swbp-vocab-pub/)

#### multi-purpose
  - [Protégé](http://protege.stanford.edu/)
  - [GraphDB](http://graphdb.ontotext.com/)

#### query
  - [SPARQL by Example: The Cheat Sheet](http://www.iro.umontreal.ca/~lapalme/ift6281/sparql-1_1-cheat-sheet.pdf)
  - [bio2rdf query repository](https://github.com/bio2rdf/bio2rdf-scripts/wiki/Query-repository)
  - [Virtuoso SPARQL Query Editor](http://lod.openlinksw.com/sparql/)
  - [Apache Solr](http://lucene.apache.org/solr/): Apache Lucene project's open source NoSQL search platform

#### rdf tools
  - [JSON-LD validator](https://json-ld.org/playground/)
  - RDF converters: [tarql](https://tarql.github.io/) (csv files [tested 2019-04]), [GraphDB's OntoRefine](http://graphdb.ontotext.com/documentation/free/loading-data-using-ontorefine.html), and [others](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Alternative-Tabular-to-RDF-converters)
  - RDF validator: 
    - [TrueValidator](https://github.com/IDLabResearch/TurtleValidator) -- fast command-line tool
    - [Validata](https://www.w3.org/2015/03/ShExValidata/) -- online for smaller files
    - [Book on validating RDF](http://book.validatingrdf.com/)
  - [RDFLib/rdflib](https://github.com/RDFLib/rdflib): Python library for working with RDF
  - [Ontospy](https://lambdamusic.github.io/Ontospy/): Python library and CLI for inspecting and visualizing RDF models

#### rdf online
  - [Datahub](https://datahub.io/): find, share, and publish data
  - [Solid](https://solid.mit.edu/) ("social linked data"): proposed set of conventions and tools for building decentralized social applications
  - [PURL](https://archive.org/services/purl/): create persistent URLs
  - [OnToology](http://ontoology.linkeddata.es/): generates documentation, diagrams and evaluation report for ontologies
  - [Widoco](https://github.com/dgarijo/Widoco): wizard for documenting ontologies
  - [LODE: Live OWL Documentation Environment](https://github.com/essepuntato/LODE): convert OWL ontologies into html pages

#### vocabularies
  - [Linked Open Vocabularies](http://lov.okfn.org/dataset/lov/)
  - [Prefix.cc](http://prefix.cc/): namespace lookup for RDF developers
  - [sameAs](http://sameas.org/): find coreferences between different datasets
  - [Search BioPortal](https://bioportal.bioontology.org/search): find terms in BioPortal ontologies 
  - [BioPortal Annotator](https://bioportal.bioontology.org/annotator): annotate biomedical text from BioPortal ontologies
  - [LODStats](http://lodstats.aksw.org/): comprehensive statistics about RDF datasets

#### ontologies and reasoners
  - [BioPortal Ontology Browser](https://bioportal.bioontology.org/ontologies)
  - [Bioportal Ontology Recommender](https://bioportal.bioontology.org/recommender)
  - [Ontobee: MF](http://www.ontobee.org): primarily biology ontologies
  - [Bio2RDF](http://download.bio2rdf.org/files/release/3/release.html) biology ontologies, including [PubMed](http://download.bio2rdf.org/files/release/3/pubmed/pubmed.html)
  - [PAV](http://pav-ontology.github.io/pav/): lightweight ontology for tracking Provenance, Authoring and Versioning
  - [List of Reasoners](http://owl.cs.manchester.ac.uk/tools/list-of-reasoners/)

#### graph analysis
  - [Titan blog example](https://www.datastax.com/dev/blog/a-solution-to-the-supernode-problem)
  - [Stackoverflow answer #2](http://stackoverflow.com/questions/21377233/titan-vertex-centric-indices-vs-neo4j-labels): “RDF stores sort in this manner as well -- via spog pairings”
  - graph analysis “[use cases](http://www.vldb.org/pvldb/vol8/p1880-abdelaziz.pdf)”

#### linked data interfaces
  - [ResearchSpace](https://public.researchspace.org/resource/Start)
    - Open-source interactive linked data browser from the British Museum with funding from the Andrew W. Mellon Foundation
    - [on GitHub](https://github.com/researchspace/researchspace)
  - [International Image Interoperability Framework (IIIF)](http://iiif.io/)
    - Pan, zoom, highlight images; natively cooperates with LoD; used in Linked Canvas
  - [MusicBrainz test site](http://test.musicbrainz.org/)
  - [WikiData](https://www.wikidata.org/wiki/Wikidata:Introduction)
  - [Reasonator](https://tools.wmflabs.org/reasonator/)

#### linked data bibliography
  - Alocci, D., Mariethoz, J., Horlacher, O., Bolleman, J. T., Campbell, M. P., & Lisacek, F. (2015). Property Graph vs RDF Triple Store: A Comparison on Glycan Substructure Search. PLOS ONE, 10(12), e0144578. https://doi.org/10.1371/journal.pone.0144578
  - The Apache Software Foundation. (2017a, February 8). Apache TinkerPop. http://tinkerpop.apache.org/
  - The Apache Software Foundation. (2017b, February 8). TinkerPop3 Documentation. http://tinkerpop.apache.org/docs/current/reference/
  - Bloor, R. (2015, January 7). The Graph Database and the RDF Database. Inside Analysis. http://insideanalysis.com/2015/01/the-graph-database-and-the-rdf-database/
  - Brooks, P. (2017, February 6). International Classification of Diseases, Version 9 - Clinical Modification. NCBO BioPortal. http://bioportal.bioontology.org/ontologies/ICD9CM
  - Cardillo, E., Tamilin, A., Eccher, C., & Serafini, L. (2008, March 17). ICD-10 Ontology. https://dkm.fbk.eu/technologies/icd-10-ontology
  - DB-Engines. (2017). ArangoDB vs. Blazegraph vs. RDF4J vs. Virtuoso Comparison. Knowledge Base of Relational and NoSQL Database Management Systems. https://db-engines.com/en/system/ArangoDB%3BBlazegraph%3BRDF4J%3BVirtuoso
  - de Waard, A., Fluit, C., & van Harmelen, F. (2007, July). Use Case: Drug Ontology Project for Elsevier (DOPE). W3C > Semantic Web Use Cases and Case Studies. https://www.w3.org/2001/sw/sweo/public/UseCases/Elsevier/
  - Elasticsearch. (2017). The Open Source Elastic Stack [Products]. Elastic. http://www.elastic.co/products
  - Faria, D., Jiménez-Ruiz, E., Pesquita, C., Santos, E., & Couto, F. M. (2014). Towards Annotating Potential Incoherences in BioPortal Mappings. In The Semantic Web – ISWC 2014 (pp. 17–32). Springer, Cham. https://doi.org/10.1007/978-3-319-11915-1_2
  - Gene Ontology Consortium. (2007, November 9). Guide to GO Evidence Codes. http://www.geneontology.org/page/guide-go-evidence-codes
  - Gene Ontology Consortium. (2017). Ontology Related Information. http://www.geneontology.org/page/ontology-related-information
  - Ghosh, S. (2017). NDA terms. https://www.dropbox.com/s/ju4teswwo7s1766/nda-terms.json?dl=0
  - Gilbert, E. (2016, September 29). Triplestores 101: Storing Data for Efficient Inferencing. DATAVERSITY. http://www.dataversity.net/triplestores-101-storing-data-efficient-inferencing/
  - Gormley, C., & Tong, Z. (2015). Elasticsearch: The Definitive Guide (2.x). https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html
  - Harris, D. (2017, January 12). Google, IBM back new open source graph database project, JanusGraph. ARCHITECHT. https://architecht.io/google-ibm-back-new-open-source-graph-database-project-janusgraph-1d74fb78db6b
  - Hartig, O. (2014). Reconciliation of RDF* and Property Graphs. arXiv:1409.3288 [Cs]. http://arxiv.org/abs/1409.3288
  - Hastings, J., Ceusters, W., Jensen, M., Mulligan, K., & Smith, B. (2012). Representing mental functioning: Ontologies for mental health and disease. In ICBO 2012: 3rd International Conference on Biomedical Ontology. Graz: Citeseer. http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.308.236&rep=rep1&type=pdf
  - He Group. (2013, November 5). Mental Functioning Ontology. Ontobee. http://www.ontobee.org/ontology/MF
  - Institute for Genome Sciences @ University of Maryland. (2017, April 5). Disease Ontology. http://www.disease-ontology.org/
  - JanusGraph Authors. (2017a). Bulk Loading. In JanusGraph Documentation. http://docs.janusgraph.org/latest/bulk-loading.html
  - JanusGraph Authors. (2017b). JanusGraph: Distributed Graph Database. http://janusgraph.org/
  - Longabaugh, W. (2017, February 9). Combing the Hairball. http://biofabric.blogspot.com
  - Morrison, A. (2016, June 8). The promise of graph databases in public health. Next in Tech. http://usblogs.pwc.com/emerging-technology/the-promise-of-graph-databases-in-public-health/
  - Mugzach, O., Peleg, M., Bagley, S. C., Guter, S. J., Cook, E. H., & Altman, R. B. (2015). An ontology for Autism Spectrum Disorder (ASD) to infer ASD phenotypes from Autism Diagnostic Interview-Revised data. Journal of Biomedical Informatics, 56, 333–347. https://doi.org/10.1016/j.jbi.2015.06.026
  - National Center for Biomedical Ontology. (2017). NCBO BioPortal. http://bioportal.bioontology.org/
  - NCBO Wiki. (2012, May 10). Using NCBO Technology In Your Project. In NCBO Wiki. https://www.bioontology.org/wiki/index.php/Using_NCBO_Technology_In_Your_Project
  - NCBO Wiki. (2017, February 7). NCBO FAQ. In NCBO Wiki. https://www.bioontology.org/wiki/index.php/NCBO_FAQ
  - OBO Technical WG. (2015). Human Disease Ontology. The OBO Foundry. http://www.obofoundry.org/ontology/doid.html
  - OBO Technical WG. (2017a). Symptom Ontology. The OBO Foundry. http://obofoundry.org/ontology/symp.html
  - OBO Technical WG. (2017b, May 9). The OBO Foundry. Retrieved May 10, 2017, from http://www.obofoundry.org/
  - OBO-Edit. (2011, April 25). Overview. OBO-Edit. http://oboedit.org/
  - Ontology Metadata Vocabulary. (2007, September 17). Ontology Metadata Vocabulary. http://omv2.sourceforge.net/
  - Ontotext. (2013, May 9). Sources. Linked Life Data. http://linkedlifedata.com/sources
  - Pasin, M. (2017a). Ontospy. https://github.com/lambdamusic/Ontospy
  - Pasin, M. (2017b, April 27). Welcome to Ontospy’s documentation! In Ontospy. Retrieved from https://github.com/lambdamusic/Ontospy
  - Pastor Sánchez, J. A. (2013, May 20). UNESCO Thesaurus. SKOS. http://skos.um.es/unescothes/
  - PatientsLikeMe. (2017). PatientsLikeMe. https://www.patientslikeme.com/
  - Peleg, M. (2015, April 7). Autism DSM-ADI-R ontology. NCBO BioPortal. http://bioportal.bioontology.org/ontologies/ADAR/
  - schema.org. (2017, May 9). schema.org. http://schema.org/
  - Solid. (2017). Solid · GitHub. https://github.com/solid/
  - Stanford University. (2016). protégé. http://protege.stanford.edu/
  - Stevens, R. D. (2013, May 16). Which is used most for biomedical ontologies: OBO Format or OWL? Robert Stevens’ Blog. https://robertdavidstevens.wordpress.com/2013/05/16/which-is-used-most-for-biomedical-ontologies-obo-format-or-owl/
  - Systap, LLC. (2017). Blazegraph. https://www.blazegraph.com/
  - Unified Medical Language System (UMLS) Terminology Services (UTS): https://uts.nlm.nih.gov//home.html
  - US Department of Health & Human Services. (2017). uts-rest-api. https://github.com/HHS/uts-rest-api
  - Utecht, J., & Brochhausen, M. (2015). Measuring the Usability of Triple Stores for Knowledge Management on Trauma Care Organizations. CEUR Workshop Proceedings, 1546, 241–242. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4803025/pdf/nihms767827.pdf
  - van Assem, M., Malaisé, V., Miles, A., & Schreiber, G. (2007, February 9). Case 3: MeSH. A Method to Convert Thesauri to SKOS. http://thesauri.cs.vu.nl/eswc06/
  - von Schweber, E. (2007, August). Case Study: Composing Safer Drug Regimens for the Individual Patient using Semantic Web Technologies. W3C > Semantic Web Use Cases and Case Studies. https://www.w3.org/2001/sw/sweo/public/UseCases/PharmaSurveyor/
  - World Health Organization. (2016, November 29). ICD-10 Version:2016. http://apps.who.int/classifications/icd10/browse/2016/en
  - World Health Organization. (2017a, February 6). International Classification of Diseases, Version 10. NCBO BioPortal. http://bioportal.bioontology.org/ontologies/ICD10
  - World Health Organization. (2017b, February 6). International Classification of Diseases, Version 10 - Clinical Modification. NCBO BioPortal. http://bioportal.bioontology.org/ontologies/ICD10CM
  - World Health Organization. (2017c, February 6). International Classification of Diseases, Version 10 - Procedure Coding System. NCBO BioPortal. http://bioportal.bioontology.org/ontologies/ICD10PCS

### Natural Language Processing
  - Natural Language Toolkit (NLTK)
    - [NLTK Book](http://www.nltk.org/book/)
    - [Natural Language Toolkit — NLTK 3.2.4 documentation](http://www.nltk.org/)
  - scikit-learn
    - [Working With Text Data &#8212; scikit-learn 0.18.1 documentation](http://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html)
  - [FRED](http://wit.istc.cnr.it/stlab-tools/fred/demo/): tool for automatically producing RDF/OWL ontologies and linked data from natural language sentences

### Probabilistic Programming
  - [Probabilistic Programming](http://probabilistic-programming.org/wiki/Home)
  - [Jupyter Notebook Viewer](http://nbviewer.jupyter.org/github/CamDavidsonPilon/Probabilistic-Programming-and-Bayesian-Methods-for-Hackers/blob/master/Prologue/Prologue.ipynb)
  - [Probabilistic Models of Cognition - 2nd Edition](https://probmods.org/)
  - [SummerSchools – PPAML](http://ppaml.galois.com/wiki/wiki/SummerSchools)
  - [Vikash Mansinghka on Probabilistic Programming for Augmented Intelligence — MIT Media Lab](https://www.media.mit.edu/videos/mansinghka-2016-03-15/)
  - [The MIT Probabilistic Computing Project](http://probcomp.csail.mit.edu/readings/)
  - [Picture: A Probabilistic Programming Language for Scene Perception](http://mrkulk.github.io/www_cvpr15/)
  - [Welcome to CrossCat](http://probcomp.csail.mit.edu/crosscat/)
  - [Venture -- a general-purpose probabilistic programming platform](http://probcomp.csail.mit.edu/venture/)
  - [1512.05006v1.pdf](https://arxiv.org/pdf/1512.05006v1.pdf)
  - [Probabilistic Graphical Models 1: Representation | Coursera](https://www.coursera.org/learn/probabilistic-graphical-models)
  - [Bayesian Deep Learning](http://twiecki.github.io/blog/2016/06/01/bayesian-deep-learning/)

### Text-based adventure games
[_Children's Mental Health Choose Your Own Adventure_](https://curtpw.github.io/cyoa-mentalhealth/)

_Interactive Fiction_ [Wikipedia](https://en.wikipedia.org/wiki/Interactive_fiction)
  - _Colossal Cave Adventure_
    - [_Colossal Cave Adventure_](http://www.amc.com/shows/halt-and-catch-fire/colossal-cave-adventure/landing)
  - _Thy Dungeonman_
    - [_Thy Dungeonman_](http://www.homestarrunner.com/dungeonman.html)
    - [_Thy Dungeonman II_](http://www.videlectrix.com/thydungeonman2.html)
    - [_Thy Dungeonman 3_](http://www.homestarrunner.com/dman3.html)
  - _Hugo's House of Horrors_
    - [_Hugo's House of Horrors_](https://archive.org/details/msdos_Hugos_House_of_Horrors_1990)
    - [_Hugo 2: Whodunit?_](https://archive.org/details/Hugo2Whodunit)
    - [_Hugo III: Jungle of Doom_](https://archive.org/details/HugoIiiJungleOfDoom)
  - _The Oregon Trail_
    - [_The Oregon Trail_](https://archive.org/details/msdos_Oregon_Trail_The_1990)

### Cognitive Atlas
[Cognitive Atlas](https://www.cognitiveatlas.org/)
  - [Documentation](https://cogat-python.readthedocs.io/en/latest/)

### Child Mind Institute's Symptom checker
[Child Mind Institute's Symptom checker](https://childmind.org/symptomchecker/)