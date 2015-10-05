## Prerequisites:
  * You already are a member of the team _Contributors_. 
    Request it on the mailing list (qooxdoo-devel@lists.sourceforge.net).
  * You have a [clone of the catalog](https://github.com/qooxdoo-contrib/catalog/wiki/Create-or-update-a-catalog-entry#clone-the-catalog) (this very repo)

## Follow these steps:

##### Create catalog index

  * `cd catalog.git/`
  * `./bin/create-contrib-index.py`

##### Update website clone
  * `git checkout gh-pages`
  * `git submodule update --init --recursive`
  * `mv contribindex.json json/`

##### Verify local changes
  * `python -m SimpleHTTPServer 8000`
  * Check on [http://localhost:8000](http://localhost:8000) if catalog website still works and contains your updates.

##### Push changes
  * `git add json/contribindex.json`
  * `git commit ...`
  * `git push origin gh-pages`

##### Verify public changes
  * Check on [http://qooxdoo-contrib.github.io/catalog/](http://qooxdoo-contrib.github.io/catalog/) if catalog website still works and contains your updates (may take a few minutes until GitHub updates the page).