# Install SourceFerry on TrueNAS

Use the [SourceFerry Compose template](../truenas/docker-compose.yml) with the Docker-based Apps feature. The template requires Docker Engine 28 or later, Docker Compose 2.24 or later, and an initialized TrueNAS Apps pool. See the [SourceFerry requirements](../README.md#requirements) for hardware and network needs.

## Install a Custom App

1. Make a private copy of the template. Generate three independent secrets, for example by running `openssl rand -hex 32` three times. Replace `CHANGE_ME_GATEWAY`, `CHANGE_ME_CRAWLER`, and `CHANGE_ME_SEARXNG` in the copy. Only client applications need the gateway secret.
2. Leave `published` set to `18080` or choose another unused TCP port. If you already run SourceFerry in a VM, give the TrueNAS app a different host port. Keep `target` set to `8080`. For LAN clients, set `host_ip` to your TrueNAS LAN address. The template binds to `127.0.0.1` by default for local access. The gateway uses HTTP, so use a trusted network or provide HTTPS through a reverse proxy.
3. In TrueNAS, open **Apps → Discover → ⋮ → Install via YAML**. Name the app `sourceferry`, paste the configured YAML into **Custom Config**, and save. TrueNAS builds the gateway and patched crawler from the pinned SourceFerry revision and pulls the pinned SearXNG image. The first deployment can take several minutes. [TrueNAS Custom Apps documentation](https://apps.truenas.com/managing-apps/installing-custom-apps/)
4. Once the app is running, check `http://<gateway-address>:18080/ready` from the client network, using your chosen port. It should return `{"status":"ready"}`. Configure `LOCAL_WEB_GATEWAY_URL` and `LOCAL_WEB_API_TOKEN` on the client and verify both endpoints in the [API guide](API.md). You can find the gateway token in the `gateway` service's `environment` section when you open **Edit** for the installed app.

The app publishes only the gateway port. The template supplies SearXNG settings inline, so installation requires no source checkout or dataset mounts. The TrueNAS app configuration holds the secrets. Restrict access to it and keep any backups private.

## Update or roll back

Save a private copy of the active YAML. For an update, use the new release's template, transfer your existing secrets and gateway address and port, then apply it through **Apps → Installed → SourceFerry → Edit**. Use both gateway and crawler build contexts from that template so they stay on the same release. For a rollback, restore the previous YAML. Check readiness and authenticated search and fetch after each change.
