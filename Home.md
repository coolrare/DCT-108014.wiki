# Build

```sh
ng build --prod --output-path dist/demo1 --progress=false --base-href=/DCT-108014/
```

# Publish

```sh
#!/bin/bash

set -e

ng build --prod --output-path dist/demo1 --progress=false --base-href=/DCT-108014/
cd dist/demo1

git init
git co -b gh-pages
git add .
git commit -m "Initial commit for gh-pages"
git remote add origin https://github.com/coolrare/DCT-108014.git
git push -f origin gh-pages

rm -rf .git
```