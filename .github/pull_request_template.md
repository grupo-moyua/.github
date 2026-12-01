<!--
  REGLA DE LOS CHECKBOX: un checkbox = UNA TAREA QUE TIENES QUE HACER TÚ.
  Marcarlo significa "hecho", nunca "esto aplica" ni "esto es así".

  - Si una tarea NO aplica a este PR, BÓRRALA. No la dejes sin marcar.
  - Así, una casilla sin marcar significa siempre "pendiente", y el contador
    que GitHub muestra en el listado de PRs (3 of 5) dice de verdad cuánto queda.
  - Al volver al PR semanas después, todo marcado = todo ejecutado.

  Lo que no es una tarea (el tipo de cambio, las áreas que toca) va como texto,
  no como casilla. Los comentarios como este no se ven en el PR renderizado.
-->

## Resumen

<!-- Qué cambia y por qué, en 2-3 frases. Si corrige un bug, describe el síntoma que veía el usuario. Incidencia: Closes #123 -->

## Tipo y alcance

<!-- Datos de clasificación, no tareas. Borra lo que no aplique. El alcance determina qué bloques de "Despliegue post-merge" hay que rellenar. -->

**Tipo:** `feat` | `fix` | `refactor` | `perf` | `style` | `docs` | `test` | `build` | `ci` | `chore`

**Áreas que toca:** Aplicación | Cloud Functions | Reglas de seguridad | Índices | Scripts de migración | Documentación | Configuración o dependencias

## Cómo probarlo

<!-- Pasos concretos para que quien revise reproduzca el cambio: pantalla o ruta, datos necesarios y qué hacer. -->

1.
2.
3.

**Resultado esperado:**

## Tareas de verificación

<!--
  La CI ya ejecuta formato, lint, tests y build al abrir el PR: eso no se repite aquí.
  Aquí van SOLO las comprobaciones que una máquina no puede hacer por ti.
  Borra las que no apliquen.
-->

- [ ] Probado a mano en la app (solo si hay cambios de interfaz), en claro y en oscuro
- [ ] Los datos de prueba usados no han dejado basura en el entorno de desarrollo
- [ ] He leído el diff completo y no incluye secretos ni datos personales reales
- [ ] Documentación afectada actualizada (README, `docs/`, guías)

## Despliegue post-merge

<!--
  Fusionar el PR no siempre despliega: lo que no publique la CI se lanza a mano y se apunta aquí.

  Si el PR toca Cloud Functions, reglas, índices o scripts, esta sección no puede quedarse
  en checkboxes sueltos: escribe, para CADA función y CADA script, el comando exacto y
  copiable (con su carpeta, su proyecto o entorno y su orden), de forma que quien despliegue
  solo tenga que copiar y pegar.

  Los checkbox son la lista de lo que queda por lanzar: bórralos si no aplican y márcalos
  según los vayas ejecutando (también después del merge).
-->

**¿Hay algo que desplegar a mano?** Sí | No
<!-- Si es "No", borra TODO lo que queda de esta sección. -->

### 0. Desplegar siempre desde `main` actualizado

```bash
git checkout main && git pull
```

- [ ] Desplegando desde `main` con el merge de este PR ya incluido

### 1. Orden de ejecución

<!-- Numera TODO lo que hay que lanzar. Regla general: índices → reglas → functions → migración de datos → release de la aplicación. -->

| # | Qué | Entorno | Quién |
| - | --- | ------- | ----- |
| 1 |     | dev     |       |
| 2 |     | prod    |       |

### 2. Cloud Functions

<!-- Un bloque por cada grupo de funciones tocado (duplica el bloque si hay más de uno). -->

**Funciones que se redespliegan:**

```bash
# 1) desarrollo (validar aquí antes de tocar producción)
<comando de despliegue en dev>

# 2) producción
<comando de despliegue en prod>

# 3) comprobar que arrancan sin errores
<comando para ver los logs>
```

- [ ] Desplegado en `dev` y comportamiento validado allí
- [ ] Desplegado en `prod`
- [ ] Logs revisados tras el despliegue: sin errores ni reintentos

### 3. Reglas de seguridad e índices

```bash
<comando de despliegue de reglas en dev y en prod>
<comando de despliegue de índices en dev y en prod>
```

- [ ] Reglas desplegadas en `dev`
- [ ] Reglas desplegadas en `prod`
- [ ] Índices desplegados en `dev`
- [ ] Índices desplegados en `prod`
- [ ] Esperado a que los índices nuevos estén activos antes de usar la funcionalidad

### 4. Scripts de migración o carga de datos

<!-- Un bloque por cada script (duplica el bloque si hay más de uno). Comandos completos, con todos sus argumentos. -->

**Script:**
**Qué hace y a qué datos afecta:**
**Nº aproximado de registros que toca:**
**Resumen esperado al terminar:**

```bash
# 1) simulación en dev: no escribe nada
<comando con modo simulación, entorno dev>

# 2) ejecución real en dev y validación en la app
<comando, entorno dev>

# 3) simulación en prod
<comando con modo simulación, entorno prod>

# 4) ejecución real en prod
<comando, entorno prod>
```

- [ ] Simulación en `dev` ejecutada y resumen revisado
- [ ] Ejecutado en `dev` y resultado validado en la app
- [ ] Reejecutado en `dev`: la segunda pasada no cambia nada (es idempotente)
- [ ] Copia de seguridad de los datos afectados hecha antes de tocar `prod`
- [ ] Simulación en `prod` ejecutada y resumen revisado
- [ ] Ejecutado en `prod` y resumen final revisado

### 5. Release de la aplicación

<!-- Hosting web, tienda de apps, parche, extensión… lo que corresponda al proyecto. -->

```bash
<comando de release>
```

- [ ] Release publicada en producción
- [ ] Etiqueta de versión subida y release de GitHub publicada
- [ ] Flujo principal comprobado en producción tras publicar

## Riesgos y vuelta atrás

<!-- ¿Qué puede romperse? ¿Afecta a datos ya existentes en producción? ¿Cómo se revierte? Si basta con un revert, dilo. -->

**Riesgo:**

**Vuelta atrás:**

## Capturas

<!-- Antes / después si hay cambios visuales. Borra este apartado si no aplica. -->

| Antes | Después |
| ----- | ------- |
|       |         |

## Notas para quien revisa

<!-- Opcional: decisiones de diseño, alternativas descartadas, deuda asumida o partes del diff en las que quieres foco. -->

## Sesión del agente de IA

<!-- Si el PR lo ha generado una sesión de un agente (Claude Code, Codex…), enlázala: ahí están el razonamiento, los comandos y las pruebas. Si no, borra este apartado. -->

**Sesión que generó el PR:**
