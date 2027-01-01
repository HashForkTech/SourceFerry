# Prepare a TrueNAS Community catalog submission

Independent developers can contribute to the Community train. TrueNAS maintainers review the app, and the catalog publishes it after acceptance. [TrueNAS contributor guide](https://github.com/truenas/apps/blob/master/CONTRIBUTIONS.md)

The [catalog definition](../truenas/catalog/sourceferry) targets TrueNAS 25.10 or later on x86-64. The three services use `restart: unless-stopped`. The install form uses three distinct credentials and publishes only the gateway, by default at TCP port `30750`. The [Custom App template](../truenas/docker-compose.yml) remains available for direct YAML installation.

## Release and verify the images

1. Publish a GitHub release tagged `v0.1.0` from the revision containing the deployment changes. The [image workflow](../.github/workflows/publish-images.yml) builds and tests the images and pushes them to GHCR. Run the workflow manually with a blank release tag for a build-only check. To retry a failed image upload, run it manually with the published release tag.
2. Set both GHCR packages to public on first publication. Verify anonymous pulls of `ghcr.io/hashforktech/sourceferry-gateway:0.1.0` and `ghcr.io/hashforktech/sourceferry-crawler:0.1.0`. In `ix_values.yaml`, append each published digest to its tag using `0.1.0@sha256:<digest>`. Keep `app_version` aligned with the upstream release. [GitHub Container Registry documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
3. Copy `truenas/catalog/sourceferry` into `ix-dev/community/sourceferry` in a checkout of [truenas/apps](https://github.com/truenas/apps). Recheck the latest library version and port availability before submission. Run the upstream tests from that checkout with Docker installed and running:

   ```sh
   ./.github/scripts/port_validation.py
   ./.github/scripts/ci.py --train community --app sourceferry --test-file basic-values.yaml --wait=true
   ```

4. Verify that `/ready` returns HTTP 200, authenticated `/search` returns results, and authenticated `/fetch` returns Markdown. Use the fixture key only for this check, with the fixture bound to loopback. Install the catalog variant on a test TrueNAS system and verify that it starts after reboot. Use an isolated test instance for these checks.

## Submit for review

Open the app-addition issue requested by TrueNAS, then submit a pull request containing the files under `ix-dev/community/sourceferry`. Include the release links, test results, and [blue catalog icon](../truenas/catalog/sourceferry-icon-blue.png). The icon URL in `app.yaml` is provisional until the reviewers upload the icon to their CDN. Check the LLM disclosure box on the [app-addition PR template](https://github.com/truenas/apps/blob/master/.github/PULL_REQUEST_TEMPLATE/app_addition.md).

The selected icon was created with the built-in ImageGen tool by recoloring a draft with this prompt.

```text
Recolor this square SourceFerry catalog icon only. Keep the existing composition and every shape, size, position, margin, and negative-space cutout: three source dots and curved paths converge through the oval gateway, then connect to the document. Change the dark green background and its cutouts to deep midnight navy #071A38, change all mint dots and paths to saturated sky blue #4DAAFF, change the oval ring to cornflower blue #82B8FF, and change the ivory document to ice blue #E7F2FF. Solid flat fills, crisp edges, no green, no text, no new elements. Same framing.
```
