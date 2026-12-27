

# Verifying the caching layers

After cdk deploy completes, note the Amazon CloudFront distribution domain from the stack output and confirm that each behavior does what you configured. The X-Cache and Age response headers tell you whether CloudFront served from cache or forwarded to the origin.

The following commands check the cache status of each behavior. Replace `{{distribution-domain}}` with your CloudFront distribution domain:

```bash
export CDN="https://{{distribution-domain}}.cloudfront.net"

# 1. Static asset - expect a cache HIT on the second request
curl -sI "$CDN/static/app.css" | grep -i "x-cache"
curl -sI "$CDN/static/app.css" | grep -i "x-cache"   # "Hit from cloudfront"

# 2. Product image - 30-day TTL, expect HIT after warm-up
curl -sI "$CDN/images/AnySmartProduct-1.png" | grep -iE "x-cache|age"

# 3. Product API - 60-second TTL; repeat within 60s for a HIT, wait >60s for a MISS
curl -sI "$CDN/api/products/1234567890abcdef0" | grep -iE "x-cache|age"

# 4. Dynamic page - default behavior, expect MISS every time (CACHING_DISABLED)
curl -sI "$CDN/cart" | grep -i "x-cache"              # "Miss from cloudfront"
```

Then confirm the origin lock-down worked. A request sent directly to the Application Load Balancer (ALB) DNS name bypasses CloudFront, so it doesn't carry the X-Origin-Verify header and returns 403. Replace `{{alb-dns-name}}` with your ALB DNS name:

```bash
curl -sI "http://{{alb-dns-name}}/api/products/1234567890abcdef0" -o /dev/null -w "%{http_code}\n"   # 403
```

If any behavior returns an unexpected result, check the path pattern order and the cache policy attached to that behavior.