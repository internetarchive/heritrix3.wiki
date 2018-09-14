The BdbFrontier visits URIs and discovered sites in a generally
breadth-first manner.  It offers configuration options for controlling
how it throttles activity against particular hosts.  Other configuration
options allow a bias towards finishing hosts in progress ("site-first"
crawling) or cycling among all hosts with pending URIs.

Discovered URIs are only crawled once.  The exception is `robots.txt`
and DNS information, which can be configured so that it is refreshed at
specific intervals for each host.

As of Heritrix 3.1, there are two new properties.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Property Name</p></th>
<th><p>Default</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>largestQueuesCount</p></td>
<td><p>20</p></td>
<td><p>This property controls how many of the largest queues are tracked and reported in the &quot;frontier report&quot;.<br />
</p></td>
</tr>
<tr class="even">
<td><p>maxQueuesPerReportCategory<br />
</p></td>
<td><p>2000</p></td>
<td><p>This property controls the maximum number of queues per category listed in the &quot;frontier report&quot;.<br />
</p></td>
</tr>
</tbody>
</table>

Note that the largest-queues information may be approximate when queues
shrink out of the top-N or the value is changed mid-crawl. The list is
updated only when a queue grows into the largest group.

### Implementation Details

The storage of the queue is managed via an embedded [BDB JE](http://www.oracle.com/technetwork/database/berkeleydb/overview/index-093405.html) database. This is a simple Key-Value store, so the multitude of queues are implemented as key prefixes. Each CrawlURI is stored in the BDB database as a binary blob serialised using Kryo, under a key that combines the queue prefix (classKey) and the crawl priority of the CrawlURI.

The list of active/snoozed/etc. queues is held in memory, and written to disk during checkpointing in JSON format. Hence, if the frontier database is reused without resuming from a checkpoint, all the CrawlURIs are still there, but they won't be visited unless the crawl comes across a new CrawlURI that belongs to the same queue. At that point, the frontier will examine the database and find more work to do.

This is all done using a `ObjectIdentityBdbManualCache` which makes it possible to interact with the database as a simple collection while only holding in memory those things that are needed.

Updating the contents of the frontier from multiple threads requires care, as changes have to be made and committed to disk without conflicts occurring. Once any changes have been made to e.g. a WorkQueue, the `wq.makeDirty()` call is used to initiate a process where the WorkQueue is serialised out to disk and read back in again (to ensure consistency, but dropping any transient fields). This means updates to each WorkQueue must be synchronised across threads so no two updates are happening at the same time. e.g.

```
    synchronized (wq) {
      ...do updates...
      wq.makeDirty();
    }
```
