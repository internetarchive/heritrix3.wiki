For an overview of this release, see [A New Release of Heritrix 3](https://netpreserveblog.wordpress.com/2019/02/19/a-new-release-of-heritrix-3/).

The following summarises the changes since late 2017.

## Bugfixes

* [ToeThread death when using HighestUriPrecedenceProvider](https://github.com/internetarchive/heritrix3/issues/221)
* [Add checks to guard against server sending 304 in error](https://github.com/internetarchive/heritrix3/issues/229)
* [Ensure scope logs have different names per job](https://github.com/internetarchive/heritrix3/pull/226)
* HBase fixes: [#222](https://github.com/internetarchive/heritrix3/pull/222), [#243](https://github.com/internetarchive/heritrix3/pull/223), [#224](https://github.com/internetarchive/heritrix3/pull/224)
* [Do not checkpoint if crawl job has not started](https://github.com/internetarchive/heritrix3/pull/227)
* [Resolved significant BDBFrontier thread safety issues](https://github.com/internetarchive/heritrix3/issues/212)
* [HTML extractor does not handle the base href correctly when it's relative](https://github.com/internetarchive/heritrix3/issues/208)
* [Catch exceptions scoping outlinks to stop them from derailing process](https://github.com/internetarchive/heritrix3/pull/197)
* [Fix for test failures in a workspace on NFS-mounted filesystem](https://github.com/internetarchive/heritrix3/pull/196)
* [Enforce robots.txt character limit per char not per line](https://github.com/internetarchive/heritrix3/pull/192)
* [Treat a failed fetch (e.g. socket timeout) of robots.txt the same way as http errors](https://github.com/internetarchive/heritrix3/pull/187)
* [Allow JavaDNS to be disabled as part of resolving outstanding build and test issues](https://github.com/internetarchive/heritrix3/pull/190)
* [WARCLimitEnforcer.java - Add support for multiple warc writers.](https://github.com/internetarchive/heritrix3/pull/189)

## Additions:

* [By default only execute decide rules if they might change the outcome](https://github.com/internetarchive/heritrix3/pull/220) **NOTE that this is potentially a breaking change IF decide rules have side effects you rely on!**
* [Can now deploy to Maven Central](https://github.com/internetarchive/heritrix3/wiki/HOWTO%20Ship%20a%20Heritrix%20Release#release-to-maven-central)
* [Add a simple way to launch the `latest` checkpoint](https://github.com/internetarchive/heritrix3/pull/215)
* [Add parameter to allow even distribution for parallel queues.](https://github.com/internetarchive/heritrix3/pull/205)
