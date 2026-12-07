# CLAUDE.md — islandora-skosmos

> **Archived for now (future work).** Parked on 2026-12-07. Nothing here is deployed to
> PROD. Don't start new work without the owner's go-ahead.

Publishes an Islandora taxonomy vocabulary as linked data: the `skos_export` Drupal module
(settings form, permanent identifiers, URI resolver with content negotiation, Drush
commands, cron sync to a triple store) plus a Skosmos container behind Traefik. Built for
the SACDA Thesaurus (`sacda_thesaurus`) but works with any vocabulary. README.md is the
full guide.

## Layout

| Path | What |
|---|---|
| `skos_export/` | the module: `SkosBuilder` (terms → SKOS), `SkosSync` (graph replace), `Routing/ConceptRoutes` (`/<namespace>/<id>`), `Form/SettingsForm`, `Drush/Commands` |
| `docker-compose.skosmos.yml` | Skosmos service, routed at `/skosmos` |
| `composer.json` | package metadata (Composer install untested) |

## How it is used with SACDA's isle repo (DEV only)

- The isle repo's `docker-compose.skosmos.yml` overlay bind-mounts `skos_export` from this
  checkout, so DEV runs whatever branch is checked out here (`main`).
- The overlay sets `DRUPAL_CONFIG_EXCLUDE_MODULES_SKOSMOS=skos_export`, so the module's
  config stays out of the site's `config/sync`. **Never add `skos_export` to
  `core.extension.yml`** in the isle repo — it would break `cim` on PROD.
- Store: Blazegraph `skosmos` quads namespace (the only tested store).
- `drush skos:mint`, `skos:config`, `skos:sync`; cron syncs changed vocabularies and
  needs `public_url`.

## Rules

- Identifiers are permanent: minted once, never reused; retire a term by unpublishing
  (410). Identifiers are term content, not config.
- Every mapped field is public; keep internal notes unmapped.
- The SACDA Thesaurus is never matched against external authorities (LCSH etc.).
- Open questions before any public launch: final URIs on sacda.ufv.ca, a persistent
  identifier service, amd64-only Skosmos image, alias collisions.
- Never add AI attribution to commits.
