

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# ATTACH options

With an attach, you can set the following options. The extension refuses an option it doesn't know, by name, and DuckDB refuses a repeated option before the extension reads the options.


| Option | Type | Default | Description | 
| --- | --- | --- | --- | 
| `TYPE` | Keyword | None | Set to `redshift`. Required. Without it, `ATTACH ''` attaches an empty in-memory DuckDB database of that name and ignores the other options. | 
| `SECRET` | String | None | The name of an `aws` or `s3` secret that supplies the credentials, and, for the empty path, the AWS Region. Give this or `CREDENTIAL_PROVIDER`, and only one of them. | 
| `CREDENTIAL_PROVIDER` | Keyword | None | An alternative to `SECRET`. Use `aws_default_chain` for the default credential chain, or `profile` with `PROFILE` for a named profile. | 
| `PROFILE` | String | None | The named profile to use. Valid only with `CREDENTIAL_PROVIDER profile`. | 
| `REGION` | String | From the path, else from the secret | The target's AWS Region. With a path, it must name the path's AWS Region. | 
| `WORKGROUP` | String | None | The workgroup name, not its ARN. Needs `ACCOUNT_ID`. Valid only with the empty path, for a Redshift Serverless workgroup. Not valid with `CLUSTER`. | 
| `ACCOUNT_ID` | String of 12 digits | None | The account that owns the workgroup. Valid only with `WORKGROUP`. Quote it. | 
| `CLUSTER` | String | None | The cluster identifier. Valid only with the empty path, for a provisioned cluster. Not valid with `WORKGROUP`. | 
| `DATABASE` | String | `dev` | The database to connect to. Refused when the path names a database. Not valid with Amazon Redshift Serverless with express configuration. | 
| `READ_WRITE` | DuckDB option | None | Needed only when DuckDB itself is open read-only, because a Redshift handle cannot be read-only. `READ_ONLY` is refused. | 

There are no `HOST` or `PORT` options, except a `HOST` or `PORT` that repeats what the path gives. A Redshift handle cannot be read-only, so the extension always refuses `READ_ONLY`. For read-only access, use Redshift credentials with only `SELECT` grants.

**Path forms**

The path is one of the following forms:
+ An empty path, `''`, with the target given by options. The port and database come from the lookup or the defaults, or from `DATABASE`.
+ A Redshift Serverless workgroup endpoint, `redshift://{{workgroup}}.{{account-id}}.{{region}}.redshift-serverless.amazonaws.com`. The port is the URI's port, or 5439 if omitted, and the database comes from the path, from `DATABASE`, or defaults to `dev`.
+ A provisioned cluster endpoint, `redshift://{{cluster}}.{{label}}.{{region}}.redshift.amazonaws.com`, pinned to that host and port. The port is the URI's port, or 5439 if omitted.
+ A Redshift Serverless workgroup endpoint that carries a label instead of an account, `redshift://{{workgroup}}.{{label}}.{{region}}.redshift-serverless.amazonaws.com`.
+ The long-form ARN of that labelled workgroup endpoint, `arn:aws:redshift-serverless:{{region}}:{{account-id}}:workgroup/{{label}}/{{workgroup}}`.

The `redshift://` scheme is matched in any letter case. The port in a path is from 1 to 65535. A `redshift://` path carries no user information (`@`), query or fragment (`?`, `#`), percent-encoding, backslash, space, control character, or non-ASCII character, and no path below the database. The extension refuses IP addresses, custom domain names, and VPC endpoint DNS names. Any other ARN is refused, such as one that names a workgroup or namespace by its ID, or a cluster ARN.

**Value rules**

Quote `ACCOUNT_ID` and give a 12-digit string. A `WORKGROUP` name is 3 to 64 lower-case letters, digits, and hyphens. A `CLUSTER` identifier is 1 to 63 lower-case letters, digits, and hyphens, starts with a letter, and has no two hyphens in a row and none at the end. Give `REGION` as a lower-case AWS Region in the `aws` partition, such as `us-east-1`. The China, AWS GovCloud (US), isolated, and European Sovereign Cloud partitions aren't supported.

**Combining options**

The extension applies the following rules when you combine options:
+ The extension refuses a path with `WORKGROUP`, `ACCOUNT_ID`, or `CLUSTER`, because the path already names the target.
+ The extension refuses a path that names a database together with `DATABASE`.
+ The extension refuses a path with a `REGION` that names another AWS Region.
+ The extension refuses `WORKGROUP` and `CLUSTER` together. Give one target, either a Redshift Serverless `WORKGROUP` with its `ACCOUNT_ID`, or a provisioned `CLUSTER`.
+ The extension refuses `WORKGROUP` without `ACCOUNT_ID`, and `ACCOUNT_ID` without `WORKGROUP`.
+ An empty path with none of `WORKGROUP`, `CLUSTER`, `ACCOUNT_ID`, and `DATABASE` attaches Amazon Redshift Serverless with express configuration.

`ATTACH` statements written for DuckDB's `aws` extension are also accepted, for compatibility. Write new statements in the forms shown on this page. Such a statement that names a cluster by its identifier with no `DATABASE` connects to `dev`, not to the cluster's own default database, so give `DATABASE` to override it. Without `SECRET` or `CREDENTIAL_PROVIDER`, it uses your only `aws` secret, or else your only `s3` secret, whatever its `SCOPE` and including persistent secrets, and with neither it uses the AWS default credential chain. Two secrets of that type are refused, so name one with `SECRET`.