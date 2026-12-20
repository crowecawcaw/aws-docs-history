

# Managing Lambda Event Function dependencies with layers

A Lambda layer is a .zip file archive that contains supplementary code or data. Layers usually contain library dependencies, a runtime for [bring your own language (BYOL)](runtimes-custom.md), or configuration files. 

The following diagram illustrates the high-level architectural differences between two Event Functions that share dependencies. One uses Lambda layers, and the other does not.

![Comparison of two Event Functions that don't use layers, and two Event Functions that share a layer.](https://docs.aws.amazon.com/lambda/latest/dg/images/lambda-layers-diagram.png)


When you add a layer to an Event Function, Lambda extracts the layer contents into the `/opt` directory in your Event Function's [execution environment](lambda-runtime-environment.md). All natively supported Lambda runtimes include paths to specific directories within the `/opt` directory. This gives your Event Function access to your layer content. For more information about these specific paths and how to properly package your layers, see [Packaging your layer content](packaging-layers.md).

You can include up to five layers per Event Function. Also, you can use layers only with Lambda Event Functions [deployed as a .zip file archive](configuration-function-zip.md). For Event Functions [defined as a container image](images-create.md), package your preferred runtime and all code dependencies when you create the container image. For more information, see [ Working with Lambda layers and extensions in container images](https://aws.amazon.com/blogs/compute/working-with-lambda-layers-and-extensions-in-container-images/) on the AWS Compute Blog.

**Topics**
+ [When to use layers](#layers-when-to-use)
+ [Layers and layer versions](#lambda-layer-versions)
+ [How to use layers](#lambda-layers-overview)
+ [Creating and managing a layer](layers-resource.md)
+ [Packaging your layer content](packaging-layers.md)
+ [Publishing and deleting layer versions in Lambda](creating-deleting-layers.md)
+ [Adding layers to Event Functions](adding-layers.md)
+ [Controlling access to Lambda layers](layers-permissions.md)
+ [Using AWS CloudFormation with layers](layers-cfn.md)
+ [Using AWS SAM with layers](layers-sam.md)

## When to use layers
<a name="layers-when-to-use"></a>

There are multiple reasons why you might consider using layers:
+ **To reduce the size of your deployment packages.** Instead of including all of your Event Function dependencies along with your Event Function code in your deployment package, put them in a layer. This keeps deployment packages small and organized.
+ **To separate core Event Function logic from dependencies.** With layers, you can update your Event Function dependencies independent of your Event Function code, and vice versa. This promotes separation of concerns and helps you focus on your Event Function logic.
+ **To share dependencies across multiple Event Functions.** After you create a layer, you can add its layer versions to any number of Event Functions in your account. Without layers, you need to include the same dependencies in each individual deployment package.
+ **To use the Lambda console code editor.** The code editor is a useful tool for testing minor Event Function code updates quickly. However, you can't use the editor if your deployment package size is too large. Using layers reduces your package size and can unlock usage of the code editor.
+ **To lock an embedded SDK version.**The embedded SDKs might change without notice as AWS releases new services and features. You can lock a version of the SDK by [creating a Lambda layer](chapter-layers.md) with the specific version needed. The Event Function then always uses the version in the layer, even if the version embedded in the service changes.

If you're working with Lambda Event Functions in Go or Rust, we recommend against using layers. For Go and Rust Event Functions, you provide your Event Function code as an executable, which includes your compiled Event Function code along with all of its dependencies. Putting your dependencies in a layer forces your Event Function to manually load additional assemblies during the initialization phase, which can increase cold start times. For optimal performance for Go and Rust Event Functions, include your dependencies along with your deployment package.

## Layers and layer versions
<a name="lambda-layer-versions"></a>

A layer is the parent of its layer versions. A layer has its own ARN, which doesn't include a version number. A layer also has a description and tags. Create a layer before you publish layer versions.

A layer version is an immutable snapshot of a specific version of a layer. When you publish the first layer version, Lambda creates a layer version with a version number of 1. Each time you publish an update to the layer, Lambda increments the version number and creates a new layer version.

Every layer version is identified by a unique Amazon Resource Name (ARN). When adding a layer to the Event Function, you must specify the exact layer version you want to use (for example, `arn:aws:lambda:us-east-1:123456789012:layer:my-layer:{{1}}`).

**Note**  
Previously, you published layer versions without a layer. Those layer versions continue to work without any changes. To create a layer for existing layer versions, create a layer with the same layer name. The layer then lets you add a description and tags and use tag-based policies for those layer versions.

For more information about creating and managing a layer, see [Creating and managing a layer](layers-resource.md). For more information about controlling who can manage and use your layers, see [Controlling access to Lambda layers](layers-permissions.md).

## How to use layers
<a name="lambda-layers-overview"></a>

To use layers, you create a layer, package your dependencies into a .zip file archive (similar to how you [create a normal deployment package](configuration-function-zip.md)), and publish layer versions. The general process involves these steps:
+ **First, create a layer.** You create a layer once. For more information, see [Create a layer](layers-resource.md#layers-resource-create).
+ **Next, package your layer content.** This means creating a .zip file archive. For more information, see [Packaging your layer content](packaging-layers.md).
+ **Publish a layer version of the layer.** Each time that you update the layer content, package it and publish a new layer version. For more information, see [Publishing a layer version](creating-deleting-layers.md#layers-create).
+ **Add the layer version to your Event Functions.** For more information, see [Adding layers to Event Functions](adding-layers.md).