## Prerequisites:
  * You have a SDK release of qooxdoo (or master clone) locally on your machine

## Follow the steps:
  * Browse the catalog (http://qooxdoo.org/contrib/catalog/).
  * Decide which contrib you want to use.
  * On the detail page of the contrib decide which version you want to use (see *Versions*).
  * Follow the link to the `Manifest.json`
  * Dependending on the contrib you can get the contrib code from
    * get the files directly via Git (see *info/homepage* within `Manifest.json`)
    * get the files directly via SVN (see *info/download* within `Manifest.json`)
    * download the files as archive (see *info/download* within `Manifest.json`)
  * Put the contrib code into your project:
    * For example `{my-qx-project}/contribs/{my-contrib}`
  * Use the contrib within your `config.json`

    "jobs": {
      "libraries": {
        "library": [
          { "manifest": "contribs/dialog/Manifest.json" }
        ]
      }
      ...
    }

   Now the generator knows your contrib and you can use its sources.