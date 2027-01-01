# Magic Hour for Dify

Generate AI images and videos from Dify agents and workflows with the [Magic Hour API](https://docs.magichour.ai/). The plugin uploads Dify image inputs, starts asynchronous generation jobs, and retrieves completed project results without creating duplicate paid jobs.

## Tools

- **Create image** starts an AI Image Generator job and returns its project ID and charged credits.
- **Create video** starts a Text-to-Video job and returns its project ID and charged credits.
- **Animate image** uploads a Dify image, starts an Image-to-Video job, and returns its project ID and charged credits.
- **Get image project** returns current status and emits completed images when available.
- **Get video project** returns current status and signed video download links when available.

Generation is asynchronous. Keep the project ID returned by a create tool and pass that same ID to the matching get tool. A queued or rendering status is not a failed job; wait and retrieve it again. Do not repeat a create call to recover a polling delay because a second call creates another paid job.

## Configure

1. Create a Magic Hour API key at [magichour.ai/developer](https://magichour.ai/developer?tab=api-keys).
2. Install **Magic Hour** from the Dify Marketplace.
3. Enter the API key in the plugin's **Magic Hour API key** field. Dify stores it as a secret provider credential.
4. Add a create tool and its matching get tool to an agent or workflow.

Image and video generation consumes Magic Hour credits. The plugin validates credentials with `GET /v1/account`; it does not expose account details to workflows during setup.

## Connection requirements

The plugin needs outbound HTTPS access to `api.magichour.ai` and `videos.magichour.ai`. **Animate image** uploads the Dify image to a signed URL on `videos.magichour.ai`, and completed images and videos are served from there too. No proxy or other host is needed.

On self-hosted Dify, **Animate image** reads the signed Dify file URL for the
uploaded image. Set `FILES_URL` to an address both the browser and the plugin
daemon can reach. The browser also uses it for previews and downloads.

On Dify versions that support `INTERNAL_FILES_URL`, use that setting for
transfers Dify routes inside Docker, for example `http://api:5001`. See
[Dify's file URL settings](https://docs.dify.ai/en/self-host/deploy/configuration/environments).
If the plugin daemon cannot reach the signed file URL it receives,
**Animate image** can report "Invalid file URL".

## Develop and package

Requires Python 3.12 and the [Dify plugin CLI](https://docs.dify.ai/plugins/quick-start/develop-plugins/initialize-development-tools).

```sh
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python -m main
```

## Release

Change `version` in `manifest.yaml` (and `pyproject.toml`) in a PR. When it merges, the Release workflow builds `magic_hour-<version>.difypkg` and attaches it to a GitHub release. To publish it on the Dify Marketplace, open a PR to [`langgenius/dify-plugins`](https://github.com/langgenius/dify-plugins) that adds the package as `magichourhq/magic_hour/magic_hour-<version>.difypkg`.

## Privacy

See [PRIVACY.md](PRIVACY.md).
