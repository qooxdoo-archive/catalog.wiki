## Prerequisites:
  * You have a SDK release of qooxdoo (or master clone) locally on your machine

## Follow the steps:
  * Browse the catalog (http://qooxdoo.org/contrib/catalog/).
  * Decide which contrib you want to use.
  * On the detail page of the contrib decide which version you want to use (see *Versions*).
  * Follow the link to the `Manifest.json`
  * Dependending on where the contrib is hosted (e.g. GitHub or SourceForge):
    * get the files directly via Git (see *info/homepage* within `Manifest.json`)
    * get the files directly via SVN (see *info/download* within `Manifest.json`)
    * download the files as archive (see *info/download* within `Manifest.json`)
    * download the files as archive (from SourceForge): download the whole repo (http://sourceforge.net/p/qooxdoo-contrib/code/HEAD/tarball) and use just your desired contrib
  * Put the contrib code into your project:
    * For example `{my-qx-project}/contribs/{my-contrib}`
  * Use the contrib within your `config.json`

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

   Now the sources of the contrib will be incorporated during the following source/build runs of the Generator.