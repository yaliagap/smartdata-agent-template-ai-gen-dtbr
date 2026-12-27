# Proyecto final · Agente de IA en Databricks

Plantilla del proyecto final del curso **IA Generativa en Databricks** de SmartData.

Con esta plantilla construyes **el copiloto de Rutas del Sur**, una empresa de envíos: un agente que responde preguntas sobre sus documentos y consulta sus datos. El agente se despliega en Databricks Free Edition como un proyecto de código.

📋 **El reto, lo que debes construir y la rúbrica:** [`docs/PROYECTO_FINAL.md`](docs/PROYECTO_FINAL.md)
✅ **Qué viene hecho y qué haces tú, con el checklist que voy a revisar:** [Tu hoja de ruta](docs/PROYECTO_FINAL.md#tu-hoja-de-ruta)

> **Antes de empezar:** borra las secciones marcadas con 🧭 cuando ya no las necesites y completa las marcadas con ✍️.

---

## 🧭 Cómo usar esta plantilla

1. Haz clic en **Use this template → Create a new repository**. No hagas fork: el repositorio nuevo queda independiente y puede ser privado.
2. Si tu repositorio es privado, dale acceso de lectura a tu profesor (**Settings → Collaborators**).
3. En Databricks, crea una **Git folder** con la URL de tu repositorio (**Workspace → Create → Git folder**).
4. Trabaja en una rama por avance (por ejemplo `feature/s13-evaluacion`) y únela a `main` con un pull request.

## 🧭 Estructura

| Carpeta | Qué va ahí | Quién la completa |
|---|---|---|
| `databricks.yml` y `resources/` | El bundle: jobs, pipeline y App definidos como código | Tú |
| `src/ingesta/` | Parseo, limpieza, chunks e índice de búsqueda | Viene lista: solo configúrala |
| `tests/` | Pruebas de la lógica de `src/`, que corren sin Databricks | Viene con las de la ingesta; suma las tuyas |
| `src/agente/` | El agente, su configuración y sus herramientas | Tú |
| `src/evaluacion/` | Tus scorers: reglas de código, Guidelines y jueces LLM | Tú |
| `app/` | La interfaz de chat (Databricks App) | Tú, con la UI que prefieras |
| `notebooks/` | Notebooks delgados que llaman al código de `src/` | Tú (`00_setup` y `00_identidad` vienen listos) |
| `datos/proyecto/` | Tablas y documentos de Rutas del Sur, tu caso (los carga `notebooks/00_setup`) | Vienen listos |
| `datos/ejemplo_comercial_andes/` | Documentos y notebook de tablas del ejemplo de clase. Para seguir la clase completa, usa tu copia de [smartdata-comercial-andes-agent](https://github.com/yaliagap/smartdata-comercial-andes-agent) | Vienen listos: solo córrelo |
| `datos/evaluacion/` | Tus preguntas de prueba (`.jsonl`), con una semilla de 15 casos | Tú, a partir de la semilla |
| `docs/` | La guía del proyecto, tu arquitectura y tus decisiones | Tú (la guía viene lista) |
| `evidencias/` | Capturas que prueban cada entrega | Tú |

**Notebooks esperados**, en este orden. Cada uno es parte de tu entrega: los reviso para ver cómo construiste cada
pieza, así que coméntalos y deja claro qué hace cada paso.

| Notebook | Para qué |
|---|---|
| `00_setup` | **Viene listo:** crea las 7 tablas de Rutas del Sur en Unity Catalog. Córrelo primero |
| `00_identidad` | **Viene listo:** crea la identidad del agente (proyecto de Lakebase, service principal, permisos y secret scope). Cambia los nombres marcados con `TODO` y córrelo una vez por workspace |
| `01_ingesta` | Corre la ingesta de documentos y crea el índice |
| `02_herramientas` | Crea y prueba tus funciones de Unity Catalog: las herramientas del agente |
| `03_despliegue` | Crea el model service del LLM, registra el prompt, prueba el agente, lo registra en Unity Catalog y lo despliega |
| `04_evaluacion` | Mide la recuperación del índice y evalúa las respuestas del agente |
| `05_monitoreo` | Activa las trazas y los jueces en producción, y muestra el uso del modelo |
| `06_guardrails` | Crea los guardrails sobre el model service del LLM |
| `07_confirmacion` | Crea la tabla de reclamos en Lakebase y prueba la confirmación humana: aprobar y rechazar |
| `99_limpieza` | Borra lo que creaste para liberar las cuotas de Free Edition |

**Formatos:** los notebooks van en `.ipynb`, porque guardan el entorno de serverless (versión 5) y se abren listos para correr. El código reutilizable va en módulos `.py` dentro de `src/`. Las salidas de los notebooks no se suben al repositorio.

## 🧭 La ingesta (ya viene lista)

El job `ingesta_documentos` hace lo que viste en las sesiones 8 a 10, en cinco tareas:

| Tarea | Qué hace | Tabla que deja |
|---|---|---|
| `preparar` | Crea el esquema y el volumen, y deja el volumen igual a `<carpeta_datos>/documentos/`: copia lo nuevo y borra lo que ya no está | — |
| `bronze` | Lee cada PDF con pypdf y, si está disponible, con `ai_parse_document` | `documentos_bronze` |
| `silver` | Convierte cada documento en Markdown limpio, con sus secciones | `documentos_silver` |
| `gold` | Corta por sección y antepone `[documento › sección]` a cada chunk | `documentos_chunks_gold` |
| `indice` | Crea el índice gestionado de AI Search o lo sincroniza | `documentos_chunks_indice` |

Para usarla:

1. Los PDF de Rutas del Sur ya están en `datos/proyecto/documentos/`. Para cargar los del ejemplo de clase, despliega con `--var carpeta_datos=datos/ejemplo_comercial_andes`.
2. Completa los `TODO` de `databricks.yml`: catálogo y endpoint de AI Search.
3. Despliega el bundle y corre el job `ingesta_documentos`.

La lógica vive en `src/ingesta/transformaciones.py` y tiene pruebas en `tests/`. Para correrlas en tu computadora:

```bash
pip install pytest langchain-text-splitters==1.2.0
pytest tests/
```

## 🧭 Las credenciales del agente

El agente usa **su propio service principal** (nunca tu usuario) para lo que la autenticación automática no
cubre: el model service del LLM, el Prompt Registry y Lakebase. Sus credenciales viven en un **secret scope**:

- `notebooks/00_identidad` crea el service principal, el scope de tu agente y guarda ahí sus dos claves: el secret
  se genera en el notebook y va directo al scope, sin pasar por tus manos ni por el repositorio.
- El scope **no está en el bundle**: el bundle no puede generar el secret, y si declarara un scope que ya creó
  `00_identidad`, el `bundle deploy` fallaría porque ya existe. Un recurso, un solo dueño.
- El endpoint los lee como `{{secrets/<scope>/sp_client_id}}`. Un scope por agente: así se revocan y rotan
  por separado. No reutilices el scope `copiloto_andes` del curso.

## 🧭 Cómo desplegar

**Desde el workspace (recomendado):** abre `databricks.yml` en tu Git folder, haz clic en el ícono de **Deployments**, elige el target y haz clic en **Deploy**. No necesitas instalar nada.

**Desde tu computadora (opcional):**

```bash
databricks bundle validate -t dev
databricks bundle deploy -t dev
```

| Target | Para qué | Cómo se ven los recursos |
|---|---|---|
| `dev` | Probar tus cambios | `[dev tu_usuario] nombre_del_recurso` |
| `prod` | La versión que entregas | `nombre_del_recurso` |

> **Free Edition:** una cuenta tiene un solo workspace, hasta 3 Apps y hasta 5 tareas de jobs en paralelo. Las Apps se detienen solas 24 horas después de iniciarse o redesplegarse.

## 🧭 Reglas de entrega

- **Nunca subas secretos.** Tokens, contraseñas y credenciales van en un secret scope de Databricks, no en el repositorio.
- **Cada entrega es un pull request a `main`** con sus capturas en `evidencias/`.
- **Nombra las capturas** con la sesión y lo que muestran: `s12_endpoint_listo.png`, `s13_resultados_evaluacion.png`.
- **Antes de cerrar**, corre `99_limpieza` si ya no vas a usar el endpoint o la App.

---

## ✍️ ¿Qué preguntas responde este proyecto?

Escribe aquí, con ejemplos reales, lo que tu agente le resuelve a sus usuarios. Empieza por esto: si no puedes escribirlo, todavía no sabes qué estás construyendo.

- *«…»*
- *«…»*
- *«…»*

## ✍️ Arquitectura

Agrega el diagrama de tu proyecto en `docs/` y enlázalo aquí.

## ✍️ Decisiones

Explica brevemente qué elegiste y por qué: estrategia de chunks, herramientas del agente, cómo generaste el dataset de evaluación y qué scorers usaste.
