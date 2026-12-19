# FileBrowser Quantum patches

FileBrowser Quantum is great, but getting search results is kind of clumsy. I added full paths because that is what I expect from locate. This patch shows that expectation by showing the full path with a sortable Path column in search results, and the search box goes straight to Advanced Search without multiple clicks.

This is a patch and not an image, which means the base image can be used without a totally new download. This is an overlay. So make sure you apply it when new source images release.

## show-path-in-search-results.patch

Base version: upstream image gtstef/filebrowser:2.1.0-stable, source tag v2.1.0-stable

What it changes, all in the frontend:

- Advanced Search results get a real Path column, between Name and Size
- The Path column header sorts the results by path, same as the Name, Size, and Last modified headers
- Clicking the search box opens Advanced Search straight away, no quick search dropdown
- Pressing Enter in the search box also opens Advanced Search, with the query and current folder carried over
- Advanced Search opens with typing focus in the Search Terms field, and focus returns there if the page itself drops it, it only leaves when the user clicks or tabs away on purpose

Why: FileBrowser Quantum is a web front end over a locate style index, and locate shows paths. The stock search results page showed only names, with no way to see which folder a result lives in.

## How to use, for humans

You need git and Docker.

1. Get the upstream source at the exact version this patch is for

   git clone --branch v2.1.0-stable https://github.com/gtsteffaniak/filebrowser
   cd filebrowser

2. Download the patch into that folder

   curl -LO https://raw.githubusercontent.com/RaysCars/filebrowser-quantum-rayscars/main/show-path-in-search-results.patch

3. Check the patch applies cleanly, then apply it

   git apply --check show-path-in-search-results.patch
   git apply show-path-in-search-results.patch

4. Build the image

   docker build -f _docker/Dockerfile -t filebrowser-quantum-path:2.1.0 .

   On a small machine, a Raspberry Pi for example, build in stages so memory stays calm, base first, then nbuild, then the final image.

5. Run it exactly like the stock image, same config, same data folder, only the image name changes

To undo the patch before building, run git apply -R show-path-in-search-results.patch

## How to use, for an agentic AI

```text
Goal: build a patched FileBrowser Quantum image from upstream source. Do not fork, do not modify the patch, do not change any existing container, config, or data.

Inputs:

- Upstream repo: https://github.com/gtsteffaniak/filebrowser
- Required tag: v2.1.0-stable, the patch applies to this tag only
- Patch URL: https://raw.githubusercontent.com/RaysCars/filebrowser-quantum-rayscars/main/show-path-in-search-results.patch
- Patch file name: show-path-in-search-results.patch
- Dockerfile: _docker/Dockerfile in the upstream repo
- Output image tag: filebrowser-quantum-path:2.1.0

Steps, in order, stop and report on any failure:

1. git clone --branch v2.1.0-stable https://github.com/gtsteffaniak/filebrowser
2. cd filebrowser
3. curl -LO the patch URL above, into this folder
4. git apply --check show-path-in-search-results.patch, must exit 0, if not, stop and report the error verbatim
5. git apply show-path-in-search-results.patch
6. Build in three sequential stages, never in parallel, this order keeps memory low on small machines:
   docker build -f _docker/Dockerfile --target base -t filebrowser-quantum-path:2.1.0 .
   docker build -f _docker/Dockerfile --target nbuild -t filebrowser-quantum-path:2.1.0 .
   docker build -f _docker/Dockerfile -t filebrowser-quantum-path:2.1.0 .
7. Verify the image exists: docker image inspect filebrowser-quantum-path:2.1.0
8. Verify the patch is in the built frontend: the served JS bundle must contain the string sortByPath and must not contain item-full-path

Success means steps 4, 7, and 8 all pass. Report the image id, its size, and any step that failed with its exact error. Running the image, and replacing any live container, are separate decisions, do not do them as part of this task.
```

## Notes

- The patch is against `v2.1.0-stable`. When upstream releases a new version, the patch needs refreshing before it will apply cleanly.
- Upstream FileBrowser Quantum is Apache 2.0 licensed, and this patch is a derivative of its frontend code.
- Tested on arm64. The changes are frontend only, so the platform does not matter.
