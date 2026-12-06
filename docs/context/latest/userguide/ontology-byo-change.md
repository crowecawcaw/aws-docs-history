

# Change an uploaded ontology

After you upload an ontology, you can change its name and description at any time.

To change the name or description on the AWS Context console, follow these steps:

1. On the **Ontologies** page, select your ontology.

1. Choose **Actions**, and then choose **Edit details**.

1. Enter the new name or description, and then choose **Save changes**.

With the API, call [`UpdateOntology`](https://docs.aws.amazon.com/context/latest/APIReference/API_UpdateOntology.html) with the new `name` or `description`.

To change the classes, properties, or rules in an uploaded ontology, choose one of the following options:
+  **Upload an edited copy** – Choose **Actions**, and then choose **Download TTL** to get the file that you uploaded. Edit the file, and then upload it as a new ontology. Use the new ontology in place of the old one in your Agent Contexts.
+  **Start from your ontology in ontology induction** – Use your ontology as the template ontology for an ontology induction. The induction creates a draft that includes all of your ontology, and you can edit the draft before you publish it. For more information, see [Induce an ontology from documents](ontology-induce.md).

**Note**  
 AWS Context builds the ID of each item from the class’s identifying property. If you change the identifying property of a class, upload the ontology as a new ontology and use it in a new Agent Context.