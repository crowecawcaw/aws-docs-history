

# Handling cache invalidation

When a seller updates a product image, the previous version might persist at edge locations until the TTL expires, up to 30 days for images. You trigger an invalidation to force CloudFront to fetch the new version:

```bash
aws cloudfront create-invalidation \
  --distribution-id $DIST_ID \
  --paths "/images/AnySmartProduct-1.png"
```

Path-based invalidation works for individual updates. For high-volume marketplaces with thousands of daily listing changes, consider these alternatives:
+ Versioned filenames—Append a hash to the asset URL (AnySmartProduct-1-a3f8b2.png). New versions get new URLs and cache immediately without invalidation.
+ Cache-tag invalidation—Tag cached responses by product ID and invalidate all assets for a product in one operation, regardless of path.

For API cache entries (60-second TTL), the short expiration makes explicit invalidation unnecessary. A product price change propagates to all edge locations within one minute.