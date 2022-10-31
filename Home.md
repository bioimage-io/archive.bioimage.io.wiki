This wiki provides guidelines for BioImage.IO team members. Everyone in the team is more than welcome to add information here regarding the maintenance, deployment or functioning of BioImage.IO.

# Updating the documentation of BioImage.IO

## Add a new item to the sidebar

### The item (markdown) lives in `docs`

- Add the new item in [bioimage.io/docs/_sidebar.md](https://github.com/bioimage-io/bioimage.io/blob/main/docs/_sidebar.md). E.g.:
  ```
  * [Getting Started](getting_started.md)
  ```
  Documentation is rendered from the `docs` folder, so the markdown needs to live there.

### The item (markdown) lives in another repository
- Add the [alias item](https://github.com/bioimage-io/bioimage.io/blob/main/docs/index.html#L49) into the `index.html` file. For example:
  ```
        homepage: homepage,
      alias: {
        '/bioimageio_spec': 'https://raw.githubusercontent.com/bioimage-io/spec-bioimage-io/master/README.md'
      }
  ```
- Add the new item in [bioimage.io/docs/_sidebar.md](https://github.com/bioimage-io/bioimage.io/blob/main/docs/_sidebar.md). E.g.:
  ```
  * [Contribute Models](/contribute_models/README.md)
    - [Model Resource Description File (RDF)](https://bioimage.io/docs/#/bioimageio_model_spec)
  ```


