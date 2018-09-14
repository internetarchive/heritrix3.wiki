The Frontier is a Spring bean that maintains the internal state of the
crawl.  The state of the crawl contains information such as previously
crawled or discovered URIs, as well as other information relevant to the
crawl's status. 

There is only one Frontier per crawl job.

Crucially, the Heritrix3 frontier does not only store multiple queues of URLs to crawl in priority order, it also controls the crawl-delay politeness settings on a per-queue basis. i.e. it controls when CrawlURIs are due to be crawled, not just the crawl priority.

The [[Heritrix BdbFrontier]] also implements queue rotation, to ensure all queues are visited even when there are far more queues that available threads to perform the crawl.  This means Heritrix crawl queues have 'session' budgets (to handle rotation) as well as overall crawl quotas (which are applied to the whole crawl).

In Heritrix 3.0 and 3.1 there is only one kind of Frontier, the
[[Heritrix BdbFrontier]].  Other Frontiers that were included in Heritrix 1.x are no
longer supported.

For more details see:

- [[Frontier Settings]]
- [[Frontier queue budgets]]
- [[Heritrix BdbFrontier]] for technical details