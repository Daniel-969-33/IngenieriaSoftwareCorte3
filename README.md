# Prueba Lectiva

Base SvelteKit con arquitectura `feature-first/domain-first` para integrar la API de Rick and Morty.

## Run

```bash
npm install
npm run dev
```

## Check

```bash
npm run check
npm run build
```

## CI/CD

- `ci.yml`: valida `npm ci`, `npm run check` y `npm run build` en pushes y pull requests.
- `deploy-pages.yml`: publica automaticamente en GitHub Pages cada push a `main`.

En GitHub Pages, usa la fuente `GitHub Actions`.

## Estructura

- `src/lib/core`: cliente HTTP, configuracion y adaptadores.
- `src/lib/entities`: tipos y mapeos de dominio.
- `src/lib/features`: features por caso de uso.
- `src/routes`: composicion de rutas y carga de datos.
