

# Administrator controls

Administrators can restrict flows through custom permissions. A custom permission is a scope-down policy. Administrators apply it at the account, role, or user level to limit what you can do. For flows, the permissions are:
+ **Flows** restricts all flow capabilities, including creating, sharing, and running. This is the parent permission. Denying it means you can't create or run flows, including from chat.
+ **Share flows with individuals** is a child permission. When denied, you can't share with individuals.
+ **Share flows with all** is a child permission. When denied, you can't share with your entire account, but you can still share with specific people or groups if allowed.

If a capability a flow step uses, such as a connector, is disabled, that step is blocked at run time. For more information about how administrators configure custom permission profiles, see [Managing custom permissions in AWS Quick](managing-custom-permissions.md). Precedence resolves across the account, role, and user levels. Administrators can also share flows on behalf of owners, transfer ownership, and unlist flows. For more information, see [Managing assets in a AWS Quick Free or Plus account](standalone-assets.md).