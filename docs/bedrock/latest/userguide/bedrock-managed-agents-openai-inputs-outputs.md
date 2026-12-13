

# Send images and get structured output

## Images
<a name="bedrock-managed-agents-openai-inputs-outputs-images"></a>

Send images as `input_image` content with a `data:` URL or an `s3://` URL:

```json
{"role": "user", "content": [
  {"type": "input_text", "text": "What is the tracking number on this label?"},
  {"type": "input_image", "image_url": "s3://amzn-s3-demo-bucket/images/label.png"}]}
```

BMA reads S3 images as the session role, so the role needs `s3:GetObject` on them. Other URLs return 400 `Only non-empty inline image data URLs and S3 URLs are supported.`

## Structured output
<a name="bedrock-managed-agents-openai-inputs-outputs-structured-output"></a>

Set the agent's `text.format` to a JSON schema to get each reply as one JSON object with exactly the schema's fields:

```json
"agent": {
  "model": "us.openai.gpt-5.4",
  "text": {"format": {"type": "json_schema", "schema": {
    "type": "object",
    "properties": {"vendor": {"type": "string"}, "total": {"type": "number"}},
    "required": ["vendor", "total"],
    "additionalProperties": false}}}
}
```

The schema must be strict. The root is `type: object` with no top-level `oneOf`, `anyOf`, `allOf`, `enum`, or `not`. Every object sets `additionalProperties: false`, and `required` lists every property. BMA refuses other schemas at session create with a 400 that names `agent.text.format.schema`.