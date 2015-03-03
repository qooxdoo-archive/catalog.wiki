## Prerequisites:
  * You already are a member of the team _Contributors_. 
    Request it on the mailing list (qooxdoo-devel@lists.sourceforge.net).
  * For validating `Manifest.json`: a SDK release of qooxdoo (or master clone) locally on your machine.
  * For validating JSON: [JSHint](http://jshint.com/) installed.



## Two possible ways:

#### With cloning (thoroughly but more effort):

##### Clone the catalog

  * `git clone https://github.com/qooxdoo-contrib/catalog.git catalog.git`
  * `cd catalog.git`

##### Manipulate your entry

  * create/update the Manifest.json file of your contrib
  * `jshint ../contributions/{mycontrib}/Manifest.json`
  * `cd ../qooxdoo-sdk/framework && ./generate.py validate-manifest ../contributions/{mycontrib}/Manifest.json`

##### Push back changes

  * `cd ../catalog.git`
  * `git add ...`
  * `git commit ...`
  * `git push origin master`


#### Without cloning (sloppy but effortless):

  * Just create/update your `Manifest.json` files via the GitHub webinterface.
    * https://help.github.com/articles/creating-new-files/
    * https://help.github.com/articles/editing-files-in-your-repository/
  * You're already done. However, make sure that you create well-formed and valid JSON files,
    cause otherwise you break the catalog website during the next update. 


## Updating the catalog website

Now continue with [updating the catalog website](https://github.com/qooxdoo-contrib/catalog/wiki/Update-catalog-website).