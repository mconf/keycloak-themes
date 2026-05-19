# Mconf Keycloak Themes

Custom Keycloak themes for Mconf realms.

Current themes:

| Theme | Inherits from | Used by |
| --- | --- | --- |
| `mconf-internal` | `keycloak.v2` | Default Mconf-branded login theme for internal realms (Mconf staff + invited partners). |

## Repository layout

```
themes/
  mconf-internal/
    login/
      theme.properties
      resources/
        css/login.css
        img/logo.svg
      messages/
        messages_pt_BR.properties
        messages_en.properties
docs/
  development.md   How to iterate on a theme locally
  deploy.md        How to deploy themes into the Keycloak pod
```

## Quick start (local dev)

See [docs/development.md](docs/development.md) for the full loop.

```bash
docker run --rm -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin \
  -e KC_SPI_THEME_CACHE_THEMES=false \
  -e KC_SPI_THEME_CACHE_TEMPLATES=false \
  -e KC_SPI_THEME_STATIC_MAX_AGE=-1 \
  -v "$(pwd)/themes/mconf-internal:/opt/keycloak/themes/mconf-internal" \
  quay.io/keycloak/keycloak:26.1.4 start-dev
```

Then open <http://localhost:8080>, log in to the admin console, create or pick a realm, set **Realm Settings → Themes → Login theme = mconf-internal**, and reload the login page.

## Deploy to the cluster

See [docs/deploy.md](docs/deploy.md). Short version: init container clones this repo and copies `themes/*` into a volume shared with the Keycloak container.

## Adding a new theme

1. Create `themes/<name>/login/` with at least `theme.properties` and `resources/css/login.css`.
2. Set `parent=keycloak.v2` (or another theme) in `theme.properties`.
3. Iterate locally using the Docker command above (volume-mount only the new theme dir).
4. Open a PR.

## License / ownership

Internal Mconf use. Logo and brand assets belong to Mconf.
