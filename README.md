# .github

Ficheros por defecto de la organización Grupo Moyua.

| Fichero | Para qué |
|---|---|
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Plantilla que GitHub carga al abrir un pull request en cualquier repo de la organización que no tenga una propia |

## Cómo funciona

- Un repo con su propio `.github/pull_request_template.md` usa el suyo y no este.
- Para cambiar la plantilla común se edita aquí; el cambio vale desde ese momento para todos los repos que la heredan.
- Este repo es público porque GitHub lo exige para aplicar las plantillas a toda la organización: aquí no va nada interno (nombres de proyectos, comandos de despliegue reales, datos de clientes).
