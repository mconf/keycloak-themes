# Deploy themes to the Keycloak cluster

Approach: an init container clones this repository at pod start and copies the contents of `themes/` into a shared `emptyDir` volume that Keycloak mounts as `/opt/keycloak/themes`.

Caveats and design choices are explained at the bottom.

## Patch to the Keycloak StatefulSet/Deployment

```yaml
spec:
  template:
    spec:
      initContainers:
        - name: clone-themes
          image: alpine/git:latest
          command:
            - sh
            - -c
            - |
              set -eu
              git clone --depth 1 --branch main \
                https://github.com/mconf/keycloak-themes.git /src
              # Preserve built-in themes by copying our custom ones
              # into named subdirectories, never replacing the whole tree.
              mkdir -p /shared/themes
              cp -R /src/themes/. /shared/themes/
          volumeMounts:
            - name: themes
              mountPath: /shared/themes
      containers:
        - name: keycloak
          # ... existing config ...
          volumeMounts:
            - name: themes
              mountPath: /opt/keycloak/themes/mconf-internal
              subPath: mconf-internal
            # Add more subPath mounts here when new themes are added,
            # e.g. /opt/keycloak/themes/elos with subPath: elos
      volumes:
        - name: themes
          emptyDir: {}
```

The `subPath` per theme is the key trick: it mounts only that subdirectory into `/opt/keycloak/themes/<name>`, leaving Keycloak's built-in themes (`keycloak`, `keycloak.v2`, `base`) intact under the same path.

## Pinning a version

The example above clones `main`. For reproducible deploys, pin to a tag or commit SHA:

```bash
git clone --depth 1 --branch v0.1.0 https://github.com/mconf/keycloak-themes.git /src
```

Or for a SHA:

```bash
git clone --filter=blob:none https://github.com/mconf/keycloak-themes.git /src
git -C /src checkout <sha>
```

## Updating a theme in production

1. Open a PR against this repo, merge to `main`.
2. Tag a release (`vX.Y.Z`).
3. Update the tag in the Keycloak deployment's init container args.
4. Restart the Keycloak pod (`kubectl rollout restart ...`).

## Alternative: bake themes into the Keycloak image

If clone-on-boot is undesirable (e.g. no outbound git access), build a custom Keycloak image:

```dockerfile
FROM quay.io/keycloak/keycloak:26.1.4 AS builder
COPY themes /opt/keycloak/themes/

# Then run kc.sh build, etc., per Keycloak prod build instructions.
```

This adds a build step in CI but removes runtime network dependency. Trade-off: re-build and re-tag the image for every theme change.

## Notes

- Theme caching is enabled in production (default). After deploying a new theme version, restart the Keycloak pod so the cache is dropped.
- If a theme has assets larger than ~1 MB (large fonts, bitmap backgrounds), prefer the image-bake approach over the clone approach — large repos slow pod boot.
- Theme directory names in `themes/` map 1:1 to the theme picker in Realm Settings → Themes. Use lowercase, no spaces.
