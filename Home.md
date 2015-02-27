# How to ...

## Create or Update a catalog entry

### Prerequisites:
  * You are already a member of the team _Contributors_. 
    Request for that on our mailing list (qooxdoo-devel@lists.sourceforge.net).

### Follow the steps:
  * `git clone https://github.com/qooxdoo-contrib/catalog.git catalog.git`
  * `cd catalog.git`
  * create/update your Manifest.json files
  * `jshint ../path/to/catalog/Manifest.json`
  * `cd ../qooxdoo-sdk/framework && ./generate.py validate-manifest ../path/to/catalog/and/contrib/Manifest.json`
  * `cd ../catalog.git`
  * `git add ...`
  * `git commit ...`
  * `git push origin master`

## Update catalog website

### Prerequisites:
  * You are already a member of the team _Contributors_. 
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

### Follow the steps:
  * TBD
