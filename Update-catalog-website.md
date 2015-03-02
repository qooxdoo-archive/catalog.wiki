## Prerequisites:
  * You are already a member of the team _Contributors_. 
    Request for that on our mailing list (qooxdoo-devel@lists.sourceforge.net).
  * You have a clone of the catalog repo (this very repo)

## Follow the steps:
  * `cd catalog.git/bin`
  * `./create-contrib-index.py`
  * `cd ..`
  * `git checkout gh-pages`
  * `git submodule update --init --recursive`
  * `mv contribindex.json json/`
  * `python -m SimpleHTTPServer 8000`
  * Check on `http://localhost:8000` if catalog website still works and contains your updates.
  * `git add json/contribindex.json`
  * `git commit ...`
  * `git push origin gh-pages`
  * Check on `http://qooxdoo.org/contrib/catalog/` if catalog website still works and contains your updates (can take a few minutes until GitHub updates the page).