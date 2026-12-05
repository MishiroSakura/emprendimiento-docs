# Emprendimiento de desarrollo, datos e IA

Documentación del plan de negocio, publicada con [MkDocs](https://www.mkdocs.org/) en [Read the Docs](https://readthedocs.org/).

## Estructura

```
.
├── .readthedocs.yaml      # cómo compila Read the Docs
├── mkdocs.yml             # nombre del sitio, tema y menú
└── docs/
    ├── index.md           # contenido principal
    └── requirements.txt   # dependencias de Python
```

## Ver el sitio en tu computadora

```bash
pip install -r docs/requirements.txt
mkdocs serve
```

Después abrí http://127.0.0.1:8000 en el navegador.

## Publicar en Read the Docs

1. Subí esta carpeta a un repositorio de GitHub, GitLab o Bitbucket.
2. Entrá a https://app.readthedocs.org con esa misma cuenta.
3. Elegí **Add project** e importá el repositorio.
4. Read the Docs detecta `.readthedocs.yaml` y compila el sitio solo. Cada `git push` lo actualiza.

> En el plan gratuito, el repositorio y el sitio son públicos.

## Agregar páginas

Creá un archivo `.md` nuevo dentro de `docs/` y sumalo al menú en `mkdocs.yml`:

```yaml
nav:
  - Inicio: index.md
  - Precios: precios.md
```
