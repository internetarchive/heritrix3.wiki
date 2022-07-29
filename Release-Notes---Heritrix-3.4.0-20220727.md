Summary of changes since [[Release Notes - Heritrix 3.4.0-20210923]] - see the [full changelog](https://github.com/internetarchive/heritrix3/blob/master/CHANGELOG.md#340-20220727-2022-07-27) for more details.

_To Be Completed..._

### Additions

_none_

### Changes

_none_
 
### Removals

_none_
 
### Bugfixes

- Fixed issue where HTML srcset attribute was only matched in lowercase [\#477](https://github.com/internetarchive/heritrix3/issues/477)
- Sitemap links (M) are no longer treated as transclusions when limiting hops [\#469](https://github.com/internetarchive/heritrix3/issues/469)
- Fixed "java.lang.NoClassDefFoundError: Could not initialize class org.archive.util.CLibrary" on Apple Silicon [\#467](https://github.com/internetarchive/heritrix3/issues/467)
- Fixed Heritrix crashing on unexpected characters in the Content-Length header [\#449](https://github.com/internetarchive/heritrix3/issues/449)
- Fixed StringIndexOutOfBoundsException on exact major Java versions like the first JDK 17 release [\#439](https://github.com/internetarchive/heritrix3/issues/439)
- Fixed dnsjava NIO selector thread consuming 100% CPU after terminating job [\#425](https://github.com/internetarchive/heritrix3/issues/425)
- Fixed `<link href=...>` tags being treated as embed (E) links for rel values where they shouldn't be [\#263](https://github.com/internetarchive/heritrix3/issues/263)
- Fixed "RIS already open for ToeThread..." exception when crawling https pages via a proxy [\#191](https://github.com/internetarchive/heritrix3/issues/191)


