

# Web

Connect public or internal websites through the Web Crawler connector of a managed knowledge base. You set the crawl scope, such as seed URLs and URL patterns, on the connector. For the steps, see [Web Crawler](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-ds-webcrawler.html) in the *Amazon Bedrock User Guide*.

The Web Crawler connector doesn’t crawl ACLs. Every caller that can query the Agent Context can receive content extracted from crawled pages. Crawl only content that every caller may read.