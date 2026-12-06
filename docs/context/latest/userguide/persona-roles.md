

# Persona roles and what each can do

 AWS Context recognizes four responsibility-based roles. One person can hold more than one role, and in a small team one person might hold them all. The roles describe responsibilities, not AWS Identity and Access Management (IAM) identities.


| Role | What the role does with respect to access | 
| --- | --- | 
| Admin | Sets account-level boundaries: decides which sources are available to connect, creates connections to approved sources, and configures who and which agents can reach an Agent Context and in what way. The Admin manages contribution scoping and the IAM permissions that govern access. | 
| Ontology Owner | Defines and publishes the business concepts an Agent Context is built from. With respect to access, the Ontology Owner contributes within the portion of an Agent Context that its team owns. | 
| Business-unit Contributor | Layers additions on a shared baseline and curates the portion of an Agent Context that its team owns. A Contributor cannot modify another team’s definitions. This role is the subject of contribution scoping. | 
| Consumer | A person or an agent that queries an Agent Context to retrieve context. Every query is scoped to the Consumer’s identity, so a Consumer reads only what its identity is authorized to see. This role is the subject of consumption scoping. | 