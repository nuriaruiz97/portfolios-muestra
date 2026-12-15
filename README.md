# Tu primer portfolio con IA: dos and don'ts

Ejemplos de la masterclass de Nuclio Digital School. Es el mismo portfolio en dos versiones.

| Carpeta | Qué es |
| --- | --- |
| `portfolio-cutre-ia/` | Ejemplo de lo que **no** hacer: una web genérica con todos los patrones típicos de la IA |
| `portfolio-brutalista/` | Versión brutalista, con la página de detalle `proyecto-nuclio-school.html` |
| `assets/` | Imágenes compartidas |

Todo es HTML, CSS y JavaScript sin dependencias. Las tipografías se cargan desde Google Fonts.

## Verlo en local

Abre `index.html` en el navegador. También puedes levantar un servidor:

```bash
npx serve .
```

## Publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube el contenido de esta carpeta a la rama `main`.
2. Ve a **Settings → Pages**.
3. En **Source**, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. Guarda. En uno o dos minutos la web estará en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

## Capturas de nuclio.school

La página `portfolio-brutalista/proyecto-nuclio-school.html` busca dos capturas:

- `portfolio-brutalista/capturas/nuclio-home-desktop.png`
- `portfolio-brutalista/capturas/nuclio-home-movil.png`

Si no están, se ve un marco que dice «Captura pendiente».
