## To add a manifest

- create the manifest file in the ```/manifests/``` directory
- tell Jekyll to render the manifest with Liquid, by putting two lines of three dashes at the top:

```
---
---
```

- Within the manifest, use Liquid tags in the ```@id``` property and any other properties that use the local host (e.g. links to annotations json files):

```
{{ site.url }}{{ site.baseurl }}/annotations/some-annotation.json
```

This will cause the manifest to be rendered with appropriate local links when testing locally, and good github.io links when rendered by GitHub.
- Add the manifest to the list in ```_data/manifests.yml```, in this form:
```
- title: This is my new manifest
  filename: my-new-manifest.json
```
The filename should match the manifest file you created in the ```manifests``` directory. Note the two-space indentation of the ```filename``` line.

## Validating Manifests

For published manifests, use the [Presentation API Validator](https://iiif.io/api/presentation/validator/service/).

When testing locally, you can start a local instance of the validator. Follow the instructions in the [README](https://github.com/IIIF/presentation-validator). You can specify a port by appending ```--port 8081``` to the startup command.