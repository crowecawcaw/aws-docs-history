

# Granting users access to a Lambda layer

Use [identity-based policies](access-control-identity-based.md) to allow users, user groups, or roles to perform operations on Lambda layers. The following policy grants a user permission to create, get, and tag layers, list layers, publish and delete layer versions, and get layer versions to add to functions. To add a layer to a function, the user also needs permission for `lambda:CreateFunction` or `lambda:UpdateFunctionConfiguration`. The resource patterns allow the user to work in any AWS Region and with any layer version, as long as the name of the layer starts with `test-`. The exception is `lambda:ListLayers`, which supports only the `*` resource, so the user can list all layers in the account.

**Example layer development policy**  

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "ManageLayers",
            "Effect": "Allow",
            "Action": [
                "lambda:CreateLayer",
                "lambda:TagResource",
                "lambda:GetLayer",
                "lambda:PublishLayerVersion"
            ],
            "Resource": "arn:aws:lambda:*:*:layer:test-*"
        },
        {
            "Sid": "ManageLayerVersions",
            "Effect": "Allow",
            "Action": [
                "lambda:GetLayerVersion",
                "lambda:DeleteLayerVersion"
            ],
            "Resource": "arn:aws:lambda:*:*:layer:test-*:*"
        },
        {
            "Sid": "ListLayers",
            "Effect": "Allow",
            "Action": "lambda:ListLayers",
            "Resource": "*"
        }
    ]
}
```

You can also enforce layer use during function creation and configuration with the `lambda:Layer` condition. For example, you can prevent users from using layers published by other accounts. The following policy adds a condition to the `CreateFunction` and `UpdateFunctionConfiguration` actions to require that any layers specified come from account `123456789012`.

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "ConfigureFunctions",
            "Effect": "Allow",
            "Action": [
                "lambda:CreateFunction",
                "lambda:UpdateFunctionConfiguration"
            ],
            "Resource": "*",
            "Condition": {
                "ForAllValues:StringLike": {
                    "lambda:Layer": [
                        "arn:aws:lambda:*:{{123456789012}}:layer:*:*"
                    ]
                }
            }
        }
    ]
}
```

------

To ensure that the condition applies, verify that no other statements grant the user permission to these actions.

For more information about permissions for layers and layer versions, and about tag-based access control for layers, see [Controlling access to Lambda layers](layers-permissions.md).