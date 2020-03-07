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