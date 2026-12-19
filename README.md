# FileBrowser Quantum patches

Public patches for [FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser). This repo holds patch files only, not a fork. Each patch applies to a stated upstream release tag, so you build from upstream source plus the patch.

## show-path-in-search-results.patch

Base version: upstream tag `v2.1.0-stable`

What it changes, all in the frontend:

- Advanced Search results get a real Path column, between Name and Size
- The Path column header sorts the results by path, same as the Name, Size, and Last modified headers
- Clicking the search box opens Advanced Search straight away, no quick search dropdown
- Pressing Enter in the search box also opens Advanced Search, with the query and current folder carried over
- Advanced Search opens with typing focus in the Search Terms field, and focus returns there if the page itself drops it, it only leaves when the user clicks or tabs away on purpose

Why: FileBrowser Quantum is a web front end over a locate style index, and locate shows paths. The stock search results page showed only names, with no way to see which folder a result lives in.

## How to use

```bash
git clone --branch v2.1.0-stable https://github.com/gtsteffaniak/filebrowser
cd filebrowser
git apply show-path-in-search-results.patch
docker build -f _docker/Dockerfile -t filebrowser-quantum-path:2.1.0 .
```

Then run the image the same way you run the stock one, same config and data folders.

## Notes

- The patch is against `v2.1.0-stable`. When upstream releases a new version, the patch needs refreshing before it will apply cleanly.
- Upstream FileBrowser Quantum is Apache 2.0 licensed, and this patch is a derivative of its frontend code.
- Tested on a Raspberry Pi 5, Docker, arm64. The changes are frontend only, so the platform does not matter.
