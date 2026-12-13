

# Activating a program management account

To activate a program management account, a channel handshake must be accepted by the invited AWS account: the AWS management account for a Billing Transfer program management account, or the account that you designate as a Managed Services Provider program management account, which can be a member account.

**For AWS Partner Central console users:**
+ The channel handshake is automatically created when you create a program management account
+ The root email address of the invited AWS account receives a request email
+ An authorized user must access the invited AWS account using the unique link provided in the request email
+ Within the AWS console of the invited account, they can accept or reject the request

**For AWS Command Line Interface and software development kit users:**
+ You must explicitly send a program management account channel handshake request
+ The root email address of the invited AWS account receives a request email
+ The account owner must either access the invited AWS account and accept/reject through the AWS console using the provided unique link in the request email, or use AWS Command Line Interface commands from the invited AWS account to accept/reject the handshake

**Important**  
The handshake request can only be accepted or rejected by signing in to or accessing the invited AWS account. The partner who created the program management account in Partner Central must have access to this account to complete the activation process.