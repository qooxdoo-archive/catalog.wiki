# How to create/update a catalog entry

1. Request for an invitation to the team _contrib-author_.
2. Follow the steps:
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