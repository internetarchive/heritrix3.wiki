A binary distribution of Heritrix can be downloaded from the webpage
<http://builds.archive.org/maven2/org/archive/heritrix/heritrix/>.
As of writing, the latest version is 3.4.0, and a direct link to the download is <http://builds.archive.org/maven2/org/archive/heritrix/heritrix/3.4.0-SNAPSHOT/heritrix-3.4.0-20190828.200101-25-dist.tar.gz>

Once downloaded, expand the file. This works on some platforms:

``` bash
tar -xzf heritrix-3.4.0-20190828.200101-25-dist.tar.gz
```

You'll end up with a heritrix-2.0.0-SNAPSHOT directory. It contains the following subdirectories:

* bin - contains shell scripts/batch files for lauching Heritrix.
* lib - contains the third-party .jar files the Heritrix application requires to run.
* conf - contains various configuration files (such as the configuration for Java logging, and pristine versions of the bundled profiles)
* jobs - contains bundled crawl profiles (collections of settings), and is the default location where operator-created jobs are stored

The scripts in the bin subdirectory require that you set a HERITRIX_HOME environment variable:

    $ cd heritrix-2.0.0-SNAPSHOT
    $ export HERITRIX_HOME=`pwd`

You should probably edit your shell's startup file (eg, .profile) to include the definition of HERITRIX_HOME.

Once HERITRIX_HOME is set, you are ready to run Heritrix in its simplest form. See Running Heritrix for more information.