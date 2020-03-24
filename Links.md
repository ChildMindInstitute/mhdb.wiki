### Table of Contents

* [Linked data](#linked-data)
  * [resources](#resources)
  * [learning](#learn)
  * [tools](#tools)
  * [vocabularies](#vocabularies)
  * [ontologies and reasoners](#ontologies-and-reasoners)
  * [putting rdf online](#rdf-online)
  * [interfaces](#linked-data-interfaces)
* [Cognitive Atlas](#cognitive-atlas)
* [Symptom checker](#symptom-checker)
* [Analysis methods](#analysis-methods)

-- Please help keep the following links up-to-date! --

### Linked data

#### [resources](https://github.com/semantalytics/awesome-semantic-web)

#### learning
  - [Zotero public library](https://www.zotero.org/groups/2461213/linked-data)
  - [EUCLID](http://www.euclid-project.eu/index.html): EdUcational Curriculum for the usage of LInked Data
  - [Linked Data Patterns](http://patterns.dataincubator.org/book/)
  - [Linked Data - Connect Distributed Data across the Web](http://linkeddata.org/)
  - [How to Publish Linked Data on the Web](http://wifo5-03.informatik.uni-mannheim.de/bizer/pub/LinkedDataTutorial/)
  - [Best Practice Recipes for Publishing RDF Vocabularies](https://www.w3.org/TR/swbp-vocab-pub/)
  - [LOD cloud images](https://lod-cloud.net/)

#### tools
  - [Protégé](http://protege.stanford.edu/)
  - [GraphDB](http://graphdb.ontotext.com/)
  - query tools
    - [SPARQL by Example: The Cheat Sheet](http://www.iro.umontreal.ca/~lapalme/ift6281/sparql-1_1-cheat-sheet.pdf)
    - [bio2rdf query repository](https://github.com/bio2rdf/bio2rdf-scripts/wiki/Query-repository)
    - [Virtuoso SPARQL Query Editor](http://lod.openlinksw.com/sparql/)
    - [Apache Solr](http://lucene.apache.org/solr/): Apache Lucene project's open source NoSQL search platform
  - rdf tools
    - [JSON-LD validator](https://json-ld.org/playground/)
    - RDF converters: [tarql](https://tarql.github.io/) (csv files [tested 2019-04]), [GraphDB's OntoRefine](http://graphdb.ontotext.com/documentation/free/loading-data-using-ontorefine.html), and [others](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Alternative-Tabular-to-RDF-converters)
    - RDF [editors](https://hackmd.io/@zBBzH8S-St65gPm-X2Ay-A/rkyR7x4SL), such as [Linked Data Reactor](http://ld-r.org/) ([github](https://github.com/ali1k/ld-r))
    - RDF validator: 
      - [TrueValidator](https://github.com/IDLabResearch/TurtleValidator) -- fast command-line tool
      - [Validata](https://www.w3.org/2015/03/ShExValidata/) -- online for smaller files
      - [Book on validating RDF](http://book.validatingrdf.com/)
    - [RDFLib/rdflib](https://github.com/RDFLib/rdflib): Python library for working with RDF
    - [Ontospy](https://lambdamusic.github.io/Ontospy/): Python library and CLI for inspecting and visualizing RDF models
    - [d3-sparql](https://github.com/zazuko/d3-sparql): request data from SPARQL endpoints, visualize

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
  - [ontology-development-kit](https://github.com/INCATools/ontology-development-kit/): initialize Git repo for managing ontologies
  - [VOWL](http://vowl.visualdataweb.org/): Visualize OWL ontologies 

#### putting rdf online
  - [Datahub](https://datahub.io/): find, share, and publish data
  - [Solid](https://solid.mit.edu/) ("social linked data"): proposed set of conventions and tools for building decentralized social applications
  - [PURL](https://archive.org/services/purl/): create persistent URLs
  - [OnToology](http://ontoology.linkeddata.es/): generates documentation, diagrams and evaluation report for ontologies
  - [Widoco](https://github.com/dgarijo/Widoco): wizard for documenting ontologies
  - [LODE: Live OWL Documentation Environment](https://github.com/essepuntato/LODE): convert OWL ontologies into html pages

#### linked data interfaces
  - [ResearchSpace](https://public.researchspace.org/resource/Start)
    - Open-source interactive linked data browser from the British Museum with funding from the Andrew W. Mellon Foundation
    - [on GitHub](https://github.com/researchspace/researchspace)
  - [International Image Interoperability Framework (IIIF)](http://iiif.io/)
    - Pan, zoom, highlight images; natively cooperates with LoD; used in Linked Canvas
  - [MusicBrainz test site](http://test.musicbrainz.org/)
  - [Wikibase](https://wikiba.se/) and [WikiData](https://www.wikidata.org/wiki/Wikidata:Introduction)
  - [Reasonator](https://tools.wmflabs.org/reasonator/)

### Cognitive Atlas
[Cognitive Atlas](https://www.cognitiveatlas.org/)
  - [Documentation](https://cogat-python.readthedocs.io/en/latest/)

### Symptom checker
[Child Mind Institute's Symptom checker](https://childmind.org/symptomchecker/)

### Analysis methods
  - Graph analysis
    - [Titan blog example](https://www.datastax.com/dev/blog/a-solution-to-the-supernode-problem)
    - [Stackoverflow answer #2](http://stackoverflow.com/questions/21377233/titan-vertex-centric-indices-vs-neo4j-labels): “RDF stores sort in this manner as well -- via spog pairings”
    - graph analysis “[use cases](http://www.vldb.org/pvldb/vol8/p1880-abdelaziz.pdf)”
  - Natural Language Processing
    - Natural Language Toolkit (NLTK)
      - [NLTK Book](http://www.nltk.org/book/)
      - [Natural Language Toolkit — NLTK 3.2.4 documentation](http://www.nltk.org/)
    - scikit-learn
      - [Working With Text Data &#8212; scikit-learn 0.18.1 documentation](http://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html)
    - [FRED](http://wit.istc.cnr.it/stlab-tools/fred/demo/): tool for automatically producing RDF/OWL ontologies and linked data from natural language sentences
  - Probabilistic Programming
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
