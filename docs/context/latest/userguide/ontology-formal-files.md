

# Supported ontology file format

Upload your ontology as a Turtle file (`.ttl`). Turtle is a common text format for Resource Description Framework (RDF) data, and most ontology tools can save in it.

 AWS Context reads ontologies written in the Web Ontology Language (OWL). In your OWL ontology, you can also use terms from other standard vocabularies, for example:
+ RDF Schema (RDFS), for hierarchies and definitions
+ Simple Knowledge Organization System (SKOS), for labels and matching terms
+ Shapes Constraint Language (SHACL), for rules
+ Dublin Core, for metadata such as renamed terms

If your ontology is in another RDF format, such as `RDF/XML` or `JSON-LD`, export it to Turtle from your ontology tool, such as Protégé, before you upload it.