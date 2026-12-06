

# Who does what at each stage

Curation is a shared responsibility. The CDLC separates the people who decide *what* an Agent Context contains from the people who decide *who* may query it.


| Role | Responsibility | Stages | 
| --- | --- | --- | 
| Data engineers | Create connections and connection mappings, configure ingestion, and keep sources flowing. | Author, build | 
| Curators (data stewards and governance professionals) | Author the curation policies, make manual edits, and review proposals. Their approvals are the human-in-the-loop gate. | Author, review, maintain | 
| Administrators | Grant and scope IAM and resource-based access to an Agent Context. This governs access, not curation. | Governed separately (see [Governing access](governing-access.md)) | 
| Agents and consumers | Query an Agent Context and generate the session feedback that curation can learn from. | Maintain | 

Agents contribute in the maintain stage, the last of the five stages in [The stages: author, build, review, publish, maintain](cdlc-stages.md). Trace analysis learns from their sessions and proposes what it learns as changes. For more information, see [Feedback loop](feedback-loop.md).