

# Verifying webhook signatures

AWS Marketplace Storefront can sign each webhook delivery. Your endpoint can then prove that the call came from AWS Marketplace Storefront. It can also prove that no one changed the call on the way, and that it isn't a copy of an older delivery.

You turn on signing for each notification. When you set a notification secret with your webhook URL, calls to that URL include signature headers. AWS Marketplace Storefront sends notifications without a secret unsigned, so the integrations that you already have keep working.

## Signature headers
<a name="webhook-signatures-signature-headers"></a>

```http
X-Storefront-Webhook-Signature: v1=3f8a...c1
X-Storefront-Webhook-Timestamp: 1789161420
```

`X-Storefront-Webhook-Timestamp` is in Unix seconds. The signature is `v1=` followed by a lowercase hex HMAC-SHA256 digest. Header names aren't case-sensitive, so don't match them by case.

## What is signed
<a name="webhook-signatures-signed"></a>

```text
HMAC-SHA256( secret, "<timestamp>" + "." + <raw request body bytes> )
```

The signed message is the timestamp, a period, and the raw bytes of the request body. Because the timestamp is signed, no one can change it without breaking the digest.

**Important**  
Check the signature against the raw bytes of the request body, exactly as you got them. Don't parse the JSON and write it out again first. The bytes can change, and then the check fails.

## To verify a delivery
<a name="webhook-signatures-verify-delivery"></a>

1. Read the raw body bytes before any JSON parsing.

1. Read both headers. If either is missing, reject the request.

1. Reject the request if the timestamp is outside your tolerance of the current time. 300 seconds is a reasonable default.

1. Confirm that the signature starts with `v1=`, and reject versions that you don't recognize. Remove the prefix to get the hex digest.

1. Compute the hash-based message authentication code (HMAC) over `"<timestamp>." + raw_body` with your secret, hex encoded.

1. Compare your digest to the received one with a constant-time comparison.

1. Only after these checks, parse the body and act on it.

## Python example (FastAPI)
<a name="webhook-signatures-python-example-fastapi"></a>

```python
import hashlib, hmac, json, time
from fastapi import APIRouter, HTTPException, Request

WEBHOOK_SECRET = "..."   # load from your secrets manager
TOLERANCE_SECONDS = 300
router = APIRouter()

@router.post("/storefront/webhook")
async def storefront_webhook(request: Request):
    raw_body = await request.body()
    signature = request.headers.get("x-storefront-webhook-signature")
    timestamp = request.headers.get("x-storefront-webhook-timestamp")
    if not signature or not timestamp:
        raise HTTPException(400, "missing signature headers")
    try:
        ts = int(timestamp)
    except ValueError:
        raise HTTPException(400, "malformed timestamp")
    if abs(int(time.time()) - ts) > TOLERANCE_SECONDS:
        raise HTTPException(400, "timestamp outside tolerance")
    if not signature.startswith("v1="):
        raise HTTPException(400, "unsupported signature version")
    expected = hmac.new(WEBHOOK_SECRET.strip().encode("utf-8"),
                        timestamp.encode("utf-8") + b"." + raw_body,
                        hashlib.sha256).hexdigest()
    if not hmac.compare_digest(signature[3:], expected):
        raise HTTPException(401, "signature mismatch")
    return handle(json.loads(raw_body))
```

## Node.js example (Express)
<a name="webhook-signatures-node-js-example-express"></a>

Mount `express.raw()` on the webhook route so that you keep the body bytes. `express.json()` leaves only the parsed object, which can't be verified.

```javascript
const crypto = require('crypto');
const express = require('express');
const WEBHOOK_SECRET = '...';   // load from your secrets manager
const TOLERANCE_SECONDS = 300;
const app = express();

app.post('/storefront/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  const signature = req.get('X-Storefront-Webhook-Signature');
  const timestamp = req.get('X-Storefront-Webhook-Timestamp');
  if (!signature || !timestamp) return res.status(400).send('missing signature headers');
  const ts = Number(timestamp);
  if (!Number.isInteger(ts)) return res.status(400).send('malformed timestamp');
  if (Math.abs(Math.floor(Date.now() / 1000) - ts) > TOLERANCE_SECONDS) return res.status(400).send('timestamp outside tolerance');
  if (!signature.startsWith('v1=')) return res.status(400).send('unsupported signature version');
  const expected = crypto.createHmac('sha256', WEBHOOK_SECRET.trim())
    .update(Buffer.concat([Buffer.from(`${timestamp}.`), req.body])).digest('hex');
  const received = Buffer.from(signature.slice(3), 'hex');
  const computed = Buffer.from(expected, 'hex');
  if (received.length !== computed.length || !crypto.timingSafeEqual(received, computed)) {
    return res.status(401).send('signature mismatch');
  }
  return handle(JSON.parse(req.body.toString('utf8')), res);
});
```

## Requirements
<a name="webhook-signatures-requirements"></a>
+ **Compare in constant time.** Use `hmac.compare_digest` or `crypto.timingSafeEqual`, not `==`.
+ **Fail closed.** Reject a request with a missing or malformed signature header.
+ **Enforce the timestamp window.** Without it, a captured delivery can be replayed.
+ **Remove whitespace from your stored secret.** AWS Marketplace Storefront removes whitespace from the start and end of the secret before it signs.

## Related topics
<a name="webhook-signatures-related"></a>
+ [Organizations](organizations-storefront.md)
+ [Managing API keys](api-keys.md)