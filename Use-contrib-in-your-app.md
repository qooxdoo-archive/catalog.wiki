## Prerequisites:
  * You have qooxdoo locally on your machine (either SDK release or Git clone).

## Follow those steps:
  * Browse the catalog (http://qooxdoo.org/contrib/catalog/).
  * Decide which contrib you want to use.
  * On the detail page of the contrib decide which version you want to use (see *Versions*).
  * Follow the link to the `Manifest.json`
  * Depending on where the contrib is hosted (e.g. GitHub or SourceForge):
    * get the files directly via Git (see *info/homepage* within `Manifest.json`)
    * get the files directly via SVN (see *info/download* within `Manifest.json`)
    * download the files as archive (see *info/download* within `Manifest.json`)
    * download the files as archive (from SourceForge): download the whole repo (http://sourceforge.net/p/qooxdoo-contrib/code/HEAD/tarball) and use just your desired contrib
  * Put the contrib code into your project:
    * For example `{my-qx-project}/contribs/{my-contrib}`
  * Add the contrib within your `config.json` as a library:

<pre>
    "jobs": {
      "libraries": {
        "library": [
          { "manifest": "contribs/dialog/1.2/Manifest.json" }
        ]
      }
      ...
    }
</pre>

   Now when you generate the source or build version of your qooxdoo app, the sources of the contrib will be taken into account.