## Prerequisites:
  * You are already a member of the team _Contributors_. 
    Request for that on our mailing list (qooxdoo-devel@lists.sourceforge.net).
  * You have a SDK release of qooxdoo (or master clone) locally on your machine (for validating `Manifest.json`)
  * You have [JSHint](http://jshint.com/) installed (for validating JSON).

### Two possible ways:

#### With cloning (more thoroughly but more effort):
  * `git clone https://github.com/qooxdoo-contrib/catalog.git catalog.git`
  * `cd catalog.git`
  * create/update your Manifest.json files
  * `jshint ../path/to/catalog/Manifest.json`
  * `cd ../qooxdoo-sdk/framework && ./generate.py validate-manifest ../path/to/catalog/and/contrib/Manifest.json`
  * `cd ../catalog.git`
  * `git add ...`
  * `git commit ...`
  * `git push origin master`

#### Without cloning (sloppy but effortless):
  * Just create/update the `Manifest.json` files via the GitHub UI.
    * https://help.github.com/articles/creating-new-files/
    * https://help.github.com/articles/editing-files-in-your-repository/
  * You're already done. However, make sure that you create well-formed and valid JSON files,
    cause otherwise you break the catalog website during the next update. 

Now continue with [updating the catalog website](https://github.com/qooxdoo-contrib/catalog/wiki/Update-catalog-website).