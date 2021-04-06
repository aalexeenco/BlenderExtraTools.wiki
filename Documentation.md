Documentation is generated for each release using the [Sphinx](https://www.sphinx-doc.org/en/master/) tool on tag (`v?.?.?`) push and committed as sub-directories `./<tag>` to the `gh-pages` branch to be deployed to GitHub Pages.

Documentation sources are located in the `docs/source` sub-directory.

## Develop documentation locally

### Prerequisites

Install required Python modules first by executing the following command from the `docs` directory:

```
pip install -r requirements.txt 
```

### Building the docs

To build the docs in HTML format execute the `sphinx-build` command from the `docs` directory:

```
sphinx-build -M html source build -D release=<tag, e.g. v1.2.3>
``` 

