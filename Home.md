# How to ...

## Create or Update a catalog entry

### Prerequisites:
  * You are already a member of the team _contrib-author_. 
    Request for that on our mailing list (qooxdoo-devel@lists.sourceforge.net).

### Follow the steps:
  * `git clone https://github.com/qooxdoo-contrib/catalog.git catalog.git`
  * `cd catalog.git`
  * create/update files
  * `[jshint ../path/to/catalog/Manifest.json]` # JSON syntax ok?
  * `[cd ../qooxdoo-sdk/framework &&`
  * `./generate.py validate-manifest ../path/to/catalog/and/contrib/Manifest.json &&`
  * `cd ../catalog.git]` # Manifest file ok?
  * `git add ...`
  * `git commit ...`
  * `[shasum master.(zip|tar.gz)` XOR `openssl dgst -sha1 master.(zip|tar.gz)]`  # if release not needed for master
  * `git push origin master`

`[]` = optional steps - they aren't required but you shoot yourself (and others) in the foot if you commit stuff that isn't usable.

## Update the contrib index (catalog website)

### Prerequisites:
  * You are already a member of the team _contrib-author_. 
    Request for that on our mailing list (qooxdoo-devel@lists.sourceforge.net).

### Follow the steps:
  * `cd bin`
  * `./create-contrib-index.py`
  * `cd ..`
  * `git checkout gh-pages`
  * `mv contribindex.json json/`
  * `python -m SimpleHTTPServer 8000`
  * Check on `http://localhost:8000` if catalog website still works and contains your updates.
  * `git add json/contribindex.json`
  * `git commit ...`
  * `git push origin gh-pages`
  * Wait a few minutes.
  * Check on `http://qooxdoo.org/contrib/catalog/` if catalog website still works and contains your updates.

## Use contribution in app

### Prerequisites:
  * You have a clone of the qooxdoo repo (HEAD is on the tip of `master` XOR you have to change the value of `CONTRIB_CATALOG_BASEURL` in `tool/data/config/base.json` manually).

### Follow the steps:
  * TBD
