**Warning: The following content is outdated**

## Setup
A partner may generate test summaries. 

In the partner section of [collection_rdf_template.yaml](https://github.com/FynnBe/collection-bioimage-io/blob/main/collection_rdf_template.yaml) we need to specify your partner_id (e.g. 'ilastik') and your workflow which creates and deploys your test summaries.

## The partner's test workflow
Dedicated partner test workflows are triggered by the collection CI [trigger_partner_wf.yaml](https://github.com/bioimage-io/collection-bioimage-io/blob/main/.github/workflows/trigger_partner_wf.yaml) for any newly added resource version. 
For this to work the partner repository needs to invite @bioimageiobot as collaborator and the partner repository needs to implement a GitHub Actions workflow which is callable from another workflow and accepts a `pending_matrix` input:
```yaml
on:
  workflow_dispatch:
    inputs:
      pending_matrix:
        description: 'json encoded gh matrix of pending validations for new or updated resources (default: test on all resources)'
        required: true
        default: '{"include": [{"resource_id": "**", "version_id": "**"}]}'
        type: string
```

If the partner's test itself changes due to a new release, etc, or another test is added, it is the partner's (CI's) responsibility to trigger this workflow on the appropriate resources (or all).

The workflow should generate test summaries for the resource versions given by `pending_matrix`.
The RDFs of any resource version can be found in the `gh-pages` branch of the [collection-bioimage-io](https://github.com/bioimage-io/collection-bioimage-io/tree/gh-pages) repository as https://github.com/bioimage-io/collection-bioimage-io/tree/gh-pages/rdfs/<resource_id\>/\<version_id\>/rdf.yaml

Test summaries are mappings with the following keys saved as `.yaml` files:
```yaml
bioimageio_spec_version: # str
bioimageio_core_version: # str
error: # Union[None, str, Dict[str, Any]]
name: # str
nested_errors: # Optional[Dict[str, dict]]
source_name: # str
status: # Union[Literal["passed", "failed"], str]
traceback: # Optional[List[str]]
warnings: # dict
```
The current keys are defined [here](https://github.com/bioimage-io/core-bioimage-io-python/blob/f649ce9a99d82579b466607d032a4bb20dd570c6/bioimageio/core/common.py#L4).

The partner's GitHub Actions workflow should generate such test summaries and deploy them as configured in https://github.com/bioimage-io/collection-bioimage-io/blob/main/collection_rdf_template.yaml :config:partner:\<partner entry\>:test_summaries as individual yaml files `test_summary*.yaml` in the subfolder \<resource_id\>/\<version_id\> ([example](https://github.com/ilastik/bioimage-io-resources/tree/gh-pages/test_summaries/10.5281/zenodo.5749843/5877226)).

## Integrating partner test summaries
The collection-bioimage-io CI combines all partner and the bioimageio core test summaries and deploys this test summary to
https://github.com/bioimage-io/collection-bioimage-io/blob/gh-pages/rdfs/<resource_id\>/\<version_id\>.test_summary.yaml, e.g. [here](https://github.com/bioimage-io/collection-bioimage-io/blob/gh-pages/rdfs/10.5281/zenodo.5749843/5877226/test_summary.yaml)
from which the bioimage.io website renders them.

## Examples overview
### ilastik
-  repository with ilastik's test ci: https://github.com/ilastik/bioimage-io-resources
-  this github actions workflow is called by the collection CI: [test_bioimageio_resources.yaml](https://github.com/ilastik/bioimage-io-resources/blob/main/.github/workflows/test_bioimageio_resources.yaml)
-  deployed test summaries: https://github.com/ilastik/bioimage-io-resources/tree/gh-pages/test_summaries
-  config of this process in collection repo: [collection_rdf_template.yaml#L63-L68](https://github.com/bioimage-io/collection-bioimage-io/blob/7aeb323b00750b1114678870458da3844f644ac8/collection_rdf_template.yaml#L63-L68)

### deepimagej:
 - gh workflow called by collection CI: [test_bioimageio_resources.yaml](https://github.com/deepimagej/models/blob/master/.github/workflows/test_bioimageio_resources.yaml)
 - config in collection repo: [collection_rdf_template.yaml#L41-L50](https://github.com/bioimage-io/collection-bioimage-io/blob/7aeb323b00750b1114678870458da3844f644ac8/collection_rdf_template.yaml#L41-L50)
 - Specific material from [deepImageJ's model repository](https://github.com/deepimagej/models) to run the CI:
    - A drafted GitHub actions [workflow](https://github.com/deepimagej/models/blob/master/.github/workflows/test-deepimagej.yaml) to download the installation of Fiji/ImageJ and call the [deepImageJ](https://github.com/deepimagej/models/blob/master/macroDIJ.ijm) macro that processes the test image and generates an output for each of the models in the repo. The workflow will test that all the models produce the corresponding output tiff file. 
     - The workflow calls deepImageJ in headless mode
