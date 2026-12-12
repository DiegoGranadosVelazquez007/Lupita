# Lupita

Pagina publica interactiva creada con HTML, CSS y JavaScript en `index.html`.
Todas las imagenes incluidas en la experiencia estan incrustadas como datos dentro
del propio archivo, por lo que no se requieren archivos o dependencias locales.

## Ver en GitHub Pages

El sitio se publica desde la rama `main` mediante el flujo
`.github/workflows/pages.yml`. Al subir cambios a `main`, GitHub Actions genera
el artefacto con el contenido raiz del repositorio y lo publica en GitHub Pages.

La URL publica sera:

`https://diegogranadosvelazquez007.github.io/Lupita/`

Si Pages no publica todavia, en **Settings > Pages** configura **Source** como
**GitHub Actions**. GitHub Pages debe estar habilitado para el repositorio.

## Vista local

Desde la raiz del repositorio:

```sh
python3 -m http.server 8000
```

Después abre `http://localhost:8000/` en el navegador. `Lupita.html` conserva
el nombre original del archivo; `index.html` es la entrada principal publicada.
