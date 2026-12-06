

# Frequently asked questions

## 1. When do you need to switch to the legacy experience?
<a name="faq-1"></a>

The data preparation experience now supports most legacy features, so you rarely need to switch to the legacy experience. You mainly need the legacy experience for the few remaining limitations, chiefly dataset parameters, which we plan to support. For the full list of remaining limitations, see [Expanded feature support in the data preparation experience](unsupported-features.md).

## 2. Why are datasets grayed out when I try to add them in the data preparation experience? Can I combine datasets between the legacy and data preparation experiences?
<a name="faq-2"></a>

You can now use a legacy SPICE or Direct Query dataset as the parent of a dataset in the data preparation experience. The data preparation experience now supports most legacy features, so in most cases you can combine datasets across the two experiences.

A dataset might still appear grayed out when it uses a feature that the data preparation experience doesn't yet support, such as dataset parameters. For the full list of remaining limitations, see [Expanded feature support in the data preparation experience](unsupported-features.md).

**Using legacy parent datasets**

For a workflow that requires a feature that the data preparation experience doesn't yet support, you can prepare the dataset in the legacy experience. On the data preparation page, choose **Switch to legacy experience** in the top right corner. You can then create your child datasets there.

**Upgrading a legacy dataset**

When you choose **Edit dataset** on a supported legacy dataset, Quick Sight opens it in the data preparation experience. Your data sources, joins, transformations, and calculated fields carry over, so you don't need to recreate the dataset or perform a separate upgrade.

## 3. Why does Quick Sight recommend the data preparation experience over the legacy experience?
<a name="faq-3"></a>

Quick Sight developed the data preparation experience through extensive customer collaboration to address real-world analytics challenges. It prioritizes:

**Enhanced capabilities**
+ Visual transformation workflows
+ Improved process transparency
+ Advanced preparation techniques through Divergence
+ Powerful features such as Append, Aggregate, and Pivot

**Flexible adoption**

You can choose between experiences before publishing datasets, ensuring uninterrupted workflows while teams transition at their own pace. This approach allows immediate access to these capabilities while maintaining support for specialized requirements through the legacy experience.

## 4. Will Quick Sight add features that are available only in the legacy experience?
<a name="faq-4"></a>

Yes. The data preparation experience now supports most legacy features. The main remaining exception is dataset parameters, and we plan to support them. For the full list of remaining limitations, see [Expanded feature support in the data preparation experience](unsupported-features.md).

## 5. How do API changes affect existing dataset creation scripts?
<a name="faq-5"></a>

Quick Sight maintains backwards compatibility while introducing new capabilities:
+ Existing Scripts: Legacy API scripts will continue to function, creating datasets in the legacy experience
+ API Naming: Current API names remain unchanged
+ New Functionality: Additional API formats support the data preparation experience's enhanced capabilities
+ Documentation: Complete API specifications for the data preparation experience are available in our API reference

## 6. Can I convert datasets between experiences after publication?
<a name="faq-6"></a>
+ Upgrading legacy datasets: When you choose **Edit dataset** on a supported legacy dataset, Quick Sight opens it in the data preparation experience. Your data sources, joins, transformations, and calculated fields carry over.
+ One-way process: You can't convert a dataset from the data preparation experience back to the legacy experience, because of advanced feature dependencies.