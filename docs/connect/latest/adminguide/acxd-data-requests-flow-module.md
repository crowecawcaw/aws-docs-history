

# Connect flow module implementation

Use a *Connect flow module* implementation when a data request should call a published flow module in your Connect Customer instance. A flow module packages conversation logic that you author, version, and govern in Connect Customer. With this implementation type, agentic CX designer invokes that logic during a conversation and returns its output to your application. You reuse governed logic instead of standing up and maintaining an external endpoint.

When you configure a *Connect flow module* implementation, you select and review the following items:
+ The published flow module to invoke
+ The module version
+ The read-only request and response models
+ An optional mock response used for testing

**Important**  
Before a flow module appears in agentic CX designer, an administrator must publish the module and enable external invocation for it in Connect Customer. You can select only modules that an administrator has published and enabled for external invocation. For instructions on preparing a module, see [Create module as tools](contact-flow-modules.md#create-module-as-tools).

When you configure the implementation, you choose a module version. Choose **Latest** to always use the current published version of the module. When you republish the module, the data request uses the new current version. Choose a specific version number to pin the data request to that exact version. The data request keeps using that version even after you republish the module.

For a *Connect flow module* data request, the request and response models are read-only. These models derive from the module's input and output parameters, which you edit in Connect Customer. You cannot change the fields of these models in agentic CX designer. The only setting you can edit here is each field's sensitivity.

**To configure a Connect flow module data request**

1. For the implementation method, choose **Connect flow module**.

1. For the module, choose **Select Connect flow module**, then choose a module from the list.

   Only modules that are published and externally invocable appear in the list. A module that is not published, or that is not externally invocable, does not appear in the list. If you expect a module and cannot find it, prepare it as described in the prerequisites, then reopen the list.

1. For the version, choose **Select version**, then choose **Latest** or a specific version number.

1. Review the read-only request and response models.

1. (Optional) For **Mock response**, enter valid JSON. The data request uses the mock response only when you test it.

   When you test the data request in the resource editor, on the canvas, or on the application page, agentic CX designer returns this mock response and never invokes the live module. A flow module runs only in a real conversation. Author a mock response that matches the shape of the module's response model so that your tests exercise realistic data.

After you configure the implementation, add the data request to a flow so your conversation can call the module and use its results. This procedure adds a data request node that calls the module and makes the returned data available to later nodes.

Before you start, configure the *Connect flow module* implementation for the data request, including the module, version, and models. For instructions on preparing a module in Connect Customer, see [Create module as tools](contact-flow-modules.md#create-module-as-tools).

The **Payload** editor is bound to the module's declared input schema. It marks required fields.

**To use the data request in a data request node**

1. Add a data request node and select the *Connect flow module* data request you configured.

1. In the **Payload** editor, map the values to send to the module. Provide a value for each required field, either a literal value or a reference to conversation data.

1. For **Output variable**, enter a name for the variable that receives the module's result.

1. Reference the fields of the output variable in later nodes to use the returned data downstream in the conversation.

**Important**  
Saving a *Connect flow module* data request validates only the shape of the request. For example, it checks that the mock response is valid JSON and that field values are within their limits. Saving does not verify that the referenced module exists, is published, or is externally invocable.  
Saving accepts a reference to a module that is missing or ineligible. The reference fails during a live conversation, when the module cannot be invoked. Confirm that the module is published and externally invocable before you rely on the data request in production.

The following limits apply to a *Connect flow module* data request.


| Field | Constraint | 
| --- | --- | 
| **Connect flow module** | Required. The module identifier is 1 to 256 characters. | 
| **Version** | Optional. Defaults to **Latest**. A specific version is an integer of 1 or greater. | 
| **Mock response** | Optional. Up to 200,000 characters. Must be valid JSON. Used only when you test the data request. | 
| **Payload** | Optional. Bound to the module's input schema. The serialized request payload is 1 to 60,000 characters. | 
| **Output variable** | Required. A local variable name that receives the module's result. | 

The module's response is limited to 1 MiB (1,048,576 bytes). If a response is larger than this limit, agentic CX designer rejects it instead of truncating it, and the data request takes the failure path. Because the limit is measured in bytes, a response that contains multi-byte characters reaches the limit with fewer characters.

Use a mock response that matches the shape of the module's response model so that your tests behave like a real invocation. The following JSON mock response returns an order status:

```json
{
  "orderStatus": "SHIPPED",
  "estimatedDelivery": "2026-10-02",
  "carrier": "ExampleCarrier"
}
```

When you test the data request, agentic CX designer returns this response instead of invoking the module. To reference a field of this result downstream, use the output variable name. For example, if the output variable is named `orderLookup`, reference `orderLookup.orderStatus`.

In the **Payload** editor, map each required input field to a literal value or to conversation data. In the following example, replace `A12345` and `C67890` with your own order and customer identifiers.

The following JSON payload maps two values to the module's declared input fields:

```json
{
  "orderId": "A12345",
  "customerId": "C67890"
}
```