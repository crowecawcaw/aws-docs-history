

# The stages: author, build, review, publish, maintain

The lifecycle has five stages. The stages repeat; most Agent Contexts are in several stages at once as new data arrives and curators work through proposals.

Author  
Define the inputs that shape an Agent Context: connections and connection mappings to your data sources, the ontologies that provide a shared vocabulary, and the curation policy that governs how changes are applied. Curators also author changes directly in this stage, for example to add a relationship the system did not infer. For connections, see [Connecting data sources](connecting-data-sources.md). For ontologies, see [Defining ontologies](defining-ontologies.md).

Build  
 AWS Context reads your sources and assembles candidate changes. Structured sources are ingested as nodes and edges; unstructured sources are extracted first. Linking joins the sub-graphs through the ontology types they share, and ontology grounding proposes links from your ontology’s classes to the tables that instantiate them. Each candidate change becomes a changeset.

Review  
The curation policies associated with the Agent Context evaluate every changeset. A changeset that a policy permits applies on its own. One that no policy permits is held as a curation proposal for a curator to accept, edit, or reject. This is the human-in-the-loop stage.

Publish  
An applied changeset becomes part of the governed Agent Context, and retrieval sees it. Retrieval never sees a pending proposal or a rejected change: search, traversal, and agentic retrieval read published content only. A changeset’s status records the outcome: **Published** when it applied, **Pending** while it is held, suppressed when a policy or a curator rejected it, and **Failed** when it was approved but could not be written. A curation policy is itself versioned. Publishing a policy creates a new, immutable version, which the Agent Contexts associated with the policy enforce from then on.

Maintain  
 AWS Context keeps an Agent Context current after publishing. Entity resolution merges duplicates, grounding links your ontology to newly ingested tables, trace analysis mines completed agent sessions for reusable knowledge, and you respond to upstream data drift. Every change these produce goes through the same review as any other. Maintenance feeds the build and review stages, which closes the loop.