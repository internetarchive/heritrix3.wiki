This is the public wiki for the Heritrix archival crawler project.

Heritrix is the Internet Archive's open-source, extensible, web-scale, archival-quality web crawler project.

Heritrix (sometimes spelled heretrix, or misspelled or mis-said as heratrix/heritix/heretix/heratix) is an archaic word for heiress (woman who inherits). Since our crawler seeks to collect and preserve the digital artifacts of our culture for the benefit of future researchers and generations, this name seemed apt.

# Webmasters!

Heritrix is designed to respect the [robots.txt exclusion directives](http://www.robotstxt.org/robotstxt.html) and [META nofollow tags](http://www.robotstxt.org/meta.html), and collect material at a measured, adaptive pace unlikely to disrupt normal website activity.

If you notice our crawler behaving poorly – The Internet Archive uses archive.org_bot as User Agent when crawling – please contact us via the instructions on [this page](https://archive.org/details/archive.org_bot).

(If you see a different User-Agent in your logs that still says 'heritrix', it may be someone else using this open-source software. In such a case, even if we can't directly change how your site is crawled, we are happy to help you interpret your logs and identify, contact, or block the source of any troublesome crawling.)

# Downloads

The most up to date release packages are the Heritrix 3.x [dated releases](https://github.com/internetarchive/heritrix3/releases).  These are also available on [Maven Central](https://search.maven.org/search?q=g:org.archive.heritrix).

# License

Heritrix is free software; you can redistribute it and/or modify it under the terms of the Apache License, Version 2.0: http://www.apache.org/licenses/LICENSE-2.0. Some individual source code files are subject to or offered under other licenses.

For more details see https://raw.github.com/internetarchive/heritrix3/master/dist/LICENSE.txt

# Latest Releases

## Releases

Periodic dated releases are available from [Github releases tab](https://github.com/internetarchive/heritrix3/releases) and Maven Central. These are currently maintained by the National Library of Australia and previously by the UK Web Archive.

# Older releases

## Heritrix 3.3.0-LBS-2016-02 (May 2016)

A 3rd party build of Heritrix. This release uses Heritrix 3.3.0 master from May 2016. It was tested by several institutions and found to be very stable. It addresses many serious issues in 3.2.0. [Blog post about this release](https://kris-sigur.blogspot.is/2016/05/LBS-2016-02.html).

Binary (-dist) and source (-src) distributions are available at: https://sbforge.org/nexus/index.html#view-repositories;thirdparty~browsestorage

Source fork can be found here: https://github.com/Landsbokasafn/heritrix3/tree/LBS-2016-02

## Heritrix 3.2.0 (Jan 2014)

Heritrix 3.2.0 final release is now available. See the following Release Notes page on the project wiki for full details: [Release Notes - Heritrix 3.2.0](Release%20Notes%20-%20Heritrix%203.2.0)

Binary (-dist) and source (-src) distributions are available at: https://web.archive.org/web/20221008225024/http://builds.archive.org/maven2/org/archive/heritrix/heritrix/3.2.0/

## Heritrix 1.14.4 (May 2010)

Heritrix release 1.14.4 is now available at Sourceforge: https://sourceforge.net/projects/archive-crawler/files/

This is a 'micro' release with small bug fixes and improvements. Online release notes for 1.14.4 with a list of issues addressed are available at: [[Release Notes - 1.14.4]]

# Documentation

* [Heritrix 3 documentation](https://heritrix.readthedocs.io/en/latest/index.html)
* [Javadoc API documentation](https://www.javadoc.io/doc/org.archive.heritrix/heritrix-engine)
* [FAQs](FAQs)

Pages describing Heritrix 1.x, older 3.x releases and past design work are listed on the [Historical Pages](Historical-Pages) page.

# Development

As of October 2011, immediately following the 3.1.0 release, the Heritrix 3 source repository is hosted at github: https://github.com/internetarchive/heritrix3

Older source code can be found in sourceforge svn: http://sourceforge.net/scm/?type=svn&group_id=73833