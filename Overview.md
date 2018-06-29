(attempting to give an overview of how H3 works, good enough to understand what it's up to and tweak the odd crawler bean)

Heritrix Jobs
-------------

At the job level, a Heritrix crawl job has three main pipelines, known as Processor Chains, with the Frontier acting as a buffer between the first two:

* The Candidates Chain:
    * This processing incoming Crawl URIs, deciding whether to keep them (according to the Scope), and priming them to be deposited in the Frontier.
* The Frontier:
    * Crawl URIs accepted into this crawl are stored here in priority order, in a set of distinct queues.
    * Usually, there is one queue per 'authority' (e.g. `example.com:80`), and the queue management ensures the desired crawl delay is honoured for each queue.
* The Fetch Chain:
    * As Crawl URIs are emitted by the Frontier, the fetch chain processes each one and decides what to do with it, how to download it, etc.
    * This chain also performs operations like link extraction.
* The Disposition Chain:
    * One the Fetch Chain has finished, any required post-processing is handled here.
    * For example, this is where the downloaded resources are written into WARC files.


