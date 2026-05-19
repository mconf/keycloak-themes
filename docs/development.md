# Local development

Run Keycloak in Docker with theme caching disabled and the theme directory mounted as a volume. Edit CSS, refresh the browser, see the change.

## Prerequisites

- Docker
- This repo cloned locally

## Run Keycloak with the theme mounted

From the repo root:

```bash
docker run --rm -p 8080:8080 \
  --name keycloak-dev \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  -e KC_SPI_THEME_CACHE_THEMES=false \
  -e KC_SPI_THEME_CACHE_TEMPLATES=false \
  -e KC_SPI_THEME_STATIC_MAX_AGE=-1 \
  -v "$(pwd)/themes/mconf-internal:/opt/keycloak/themes/mconf-internal" \
  quay.io/keycloak/keycloak:26.1.4 start-dev
```

The three `KC_SPI_THEME_*` env vars disable Keycloak's theme cache so CSS edits show up on the next request. **Do not use these in production** (perf hit).

Mount additional themes the same way: `-v "$(pwd)/themes/<other>:/opt/keycloak/themes/<other>"`.

## Activate the theme

1. Open <http://localhost:8080>.
2. Sign in to the admin console (`admin`/`admin`).
3. Create a test realm (or import one — see *Mirroring a production realm* below).
4. **Realm Settings → Themes → Login theme** = `mconf-internal` (or whichever theme you're iterating on).
5. Save.

## Test the login screen

Open an anonymous browser window and visit:

```
http://localhost:8080/realms/<your-realm>/account
```

When not authenticated, this redirects to the login page using your selected theme.

## Iterate

Edit `themes/mconf-internal/login/resources/css/login.css`, hard-reload the browser (Ctrl+Shift+R), repeat. No need to restart the container.

If you edit `theme.properties` or messages, restart the container (those are read at startup).

## Mirroring a production realm

To test against a realm that mirrors production, export the live realm from the production Keycloak (Realm Settings → Action → Partial export, include clients/groups/roles) and import the resulting JSON via **Create realm → Upload a JSON file** in the local admin console. Secrets and identity-provider credentials are masked in the export — fill them with throwaway values for local testing.
