

# Concepts and terms for AWS Systems Manager Cloud Extensions

Learn the key terms of AWS Systems Manager Cloud Extensions, such as extension, profile, profile entry, and capability.

**Authentication**  
How clients identify themselves when they call extensions. By default, clients sign requests with the AWS credentials that the runtime has. You can instead use an extension key, which is an access key ID and a secret key that you can store in AWS Secrets Manager. You can also turn authentication off.

**Capability**  
An action that an extension requests to perform in the host environment. Examples are calling AWS service operations, accessing the file system, and running a command. Each capability requires your approval before the extension can use it.

**Extension**  
A released package that AWS publishes. After AWS publishes a release, the release doesn't change. Each release has a semantic version, release notes, and a link to documentation. An extension declares the settings that you can configure, the capabilities that it requests, and the interfaces that it serves.

**IAM execution role**  
An AWS Identity and Access Management (IAM) role that an extension assumes when it calls AWS services. You create the role. You attach permissions policies that allow the AWS actions that the extension needs to do its work. You add a trust policy that allows the role that the runtime runs as to assume the role. The capabilities that the extension declares describe those AWS actions.

**Interface**  
A way that clients reach an extension. An extension serves an HTTP interface on the local endpoint of the runtime.

**Profile**  
A named configuration context in which extensions run. A profile stores extensions and their settings so that your resources can share them. A profile holds profile entries and default values, such as the IAM execution role and the authentication setting. You can override the IAM execution role for one extension in the profile entry of that extension.

**Profile entry**  
The connection between one extension and one profile. In a profile entry, you set the version policy and the values that you specify for the extension's settings. You also approve capabilities, and you set the IAM execution role. In a given profile, you can add only one entry for each extension.

**Resource**  
A Lambda function or a container that runs the Cloud Extensions runtime. A resource uses the extensions of the profile that you point the resource to. Many resources can share the same profile.

**Settings**  
The values that you provide to configure an extension. Each extension declares its own settings. For each setting, the extension declares the type and the rules for valid values. Not every setting has a default value.

**Version policy**  
The rule that controls which versions of an extension a profile entry uses. You set the policy in the profile entry. With the automatic strategy, the runtime moves to newer versions that match a version selector such as `1.x.x`. With the manual strategy, the profile entry stays on one version that you choose.