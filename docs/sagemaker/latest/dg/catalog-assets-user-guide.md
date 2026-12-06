

# User guide

In Amazon SageMaker AI Studio, after your administrator turns on the catalog, you can find AI and data assets across your teams, check how each asset was built, and reuse it in your machine learning and generative AI tasks. You can only use the assets that you have permissions to access.

## Prerequisites
<a name="catalog-assets-user-guide-prereqs"></a>
+ An administrator must turn on cataloging for your account. For more information, see [Set up catalog](catalog-assets-set-up.md).
+ You have access to Amazon SageMaker AI Studio and permissions to view registered assets. For more information, contact your administrator.

## Find an asset
<a name="catalog-assets-user-guide-find"></a>

1. Open Amazon SageMaker AI Studio.

1. In the navigation pane, choose **Catalogs**.

1. In the search bar, enter a name, description, or business term. For example, `customer churn` returns assets associated with the `Churn Model` glossary term, even if their names don't contain those words.

1. (Optional) Filter the results by other metadata available for the asset.

## Review an asset
<a name="catalog-assets-user-guide-review"></a>

Choose an asset to open its detail page. The detail page shows the following information:
+ **Details**: asset properties, such as name, Amazon Resource Name (ARN), asset type, description, owner, and creation and last updated timestamps.
+ **Technical metadata**: such as asset type, owner, and storage location. For model versions, it also shows approval status, ML task, base foundation model, and lifecycle stage. For the metadata for each asset type, see [Supported assets](catalog-assets-supported.md).
+ **Business context**: the glossary terms and metadata forms associated with the asset.
+ **Lineage**: the jobs, datasets, feature groups, and tables that produced the asset, and the assets that depend on it. For more information, see [Trace lineage from data to AI](catalog-assets-lineage.md).

Use this information to decide whether the asset fits your use case, if you have permission to use it. As you create new assets, Amazon SageMaker AI registers them automatically.

## Use an asset
<a name="catalog-assets-user-guide-use"></a>

You can use the assets in the following ways:
+ For data and table assets, query them in a Jupyter notebook or from the catalog asset page in Amazon SageMaker AI Studio. Choose each asset on the catalog page, then choose **Query Notebook**. You can also search, discover, and use registered assets directly from your notebook. In the left panel of the Jupyter notebook, choose the Amazon SageMaker AI icon. For more information, see [Prepare your data in a notebook](https://docs.aws.amazon.com/sagemaker/latest/dg/ex1-prepare.html).
+ For models, feature groups, evaluators, and datasets, use them directly from their asset pages in Amazon SageMaker AI Studio. You can search for and discover each asset, and manage its metadata and consumption on its asset page. For more information, see [MLOps](https://docs.aws.amazon.com/sagemaker/latest/dg/mlops.html).