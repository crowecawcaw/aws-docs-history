

# Cryptographic Computing for Clean Rooms

Cryptographic Computing for Clean Rooms (C3R) is a capability in AWS Clean Rooms that you can use in addition to [analysis rules](analysis-rules.md). With C3R, organizations can bring sensitive data together to derive new insights from data analytics. At the same time, C3R cryptographically limits what any party can learn in the process. Two or more parties can use C3R to collaborate with their sensitive data. However, they must use only encrypted data in the cloud. 

The C3R encryption client is a client-side encryption tool that you can use to [encrypt](glossary.md#glossary-encryption) your data for use with AWS Clean Rooms. When you use the C3R encryption client, data remains cryptographically protected while in use in an AWS Clean Rooms collaboration. As with a regular AWS Clean Rooms collaboration, the input data is relational database tables, and you express the computation as a SQL query. However, C3R only supports a limited subset of SQL queries on encrypted data.

Specifically, C3R supports SQL JOIN and SELECT statements on cryptographically protected data. Each column in the input table can be used in exactly one of the following SQL statement types: 
+ Columns that are cryptographically protected for use in JOIN statements are called **fingerprint columns**. 
+ Columns that are cryptographically protected for use in SELECT statements are called **sealed columns**. 
+ Columns that are not cryptographically protected for use in JOIN or SELECT statements are called **cleartext columns**.

In some cases, GROUP BY statements are supported on fingerprint columns. For more information, see [Fingerprint columns](crypto-computing-column-types.md#fingerprint-columns). Currently, C3R doesn't support the use of other SQL constructs on encrypted data. These include WHERE clauses or aggregate functions like SUM and AVERAGE. This limitation applies even if the relevant analysis rules otherwise allow them.

C3R is designed to protect data in individual cells of a table. With the default configuration for C3R, your underlying data remains encrypted while in use within AWS Clean Rooms. This applies to data that you make available to third parties through a collaboration. C3R uses industry-standard AES-GCM (Advanced Encryption Standard in Galois/Counter Mode) encryption for all sealed columns. To protect fingerprint columns, it uses an industry-standard pseudorandom function known as a hash-based message authentication code (HMAC).

Although C3R encrypts the data in your tables, the following information might still be able to be inferred:
+ Information about the tables themselves, including the number of columns, column names, and the number of rows in your table.
+ As with most standard forms of encryption, C3R doesn't try to hide the length of encrypted values. C3R does offer the ability to pad encrypted values to hide the exact length of cleartexts. However, an upper bound on the length of the cleartexts in each column could still be revealed to another party.
+ Logging-level information, such as when a particular row was added to an encrypted C3R table.

For more information about C3R, see the following topics. 

**Topics**
+ [Considerations when using Cryptographic Computing for Clean Rooms](crypto-computing-considerations.md)
+ [Supported file and data types in Cryptographic Computing for Clean Rooms](crypto-computing-file-types.md)
+ [Column names in Cryptographic Computing for Clean Rooms](crypto-computing-column-names.md)
+ [Column types in Cryptographic Computing for Clean Rooms](crypto-computing-column-types.md)
+ [Cryptographic computing parameters](crypto-computing-parameters.md)
+ [Optional flags in Cryptographic Computing for Clean Rooms](crypto-computing-optional-flags.md)
+ [Queries with Cryptographic Computing for Clean Rooms](crypto-computing-queries.md)
+ [Guidelines for the C3R encryption client](crypto-computing-guidelines.md)