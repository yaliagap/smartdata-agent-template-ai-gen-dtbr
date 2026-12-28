# Proyecto final · El copiloto de Rutas del Sur

Guía y rúbrica del proyecto final del curso **IA Generativa en Databricks**.

## El reto

Rutas del Sur es una empresa de envíos con 12 agencias en 11 ciudades del Perú. Construye el **copiloto interno
de sus asesores**: un agente que los ayuda a atender a los clientes en la agencia o por teléfono.

Es el mismo patrón que el profesor construye en clase con Comercial Andes, en otro negocio:

| | Ejemplo de clase | Tu proyecto |
|---|---|---|
| Empresa | Comercial Andes (tiendas) | Rutas del Sur (envíos) |
| Quién usa el copiloto | El vendedor de tienda | El asesor de agencia o de la central |
| Datos | Pedidos, stock, clientes | Envíos, eventos, tarifas, reclamos |
| Documentos | Devoluciones, vacaciones, manual | Tarifario, reclamos y compensaciones, manual de atención |
| Cálculo | Plazo de devolución | Tarifa con peso volumétrico, compensación por retraso |
| Acción con confirmación | Registrar una devolución | Registrar un reclamo o reprogramar una entrega |
| Dato personal a proteger | DNI del cliente | DNI o RUC, teléfono y correo del cliente |

Los datos y documentos están en `datos/proyecto/`. Lee su README antes de diseñar nada.

## Antes de empezar: los límites de Free Edition

Free Edition permite **un solo endpoint de AI Search** y **un solo proyecto de Lakebase** por cuenta. El copiloto
de la clase ya usa los dos, así que tu proyecto no cabe en el mismo workspace. Elige una opción:

| Opción | Cómo | A tener en cuenta |
|---|---|---|
| **Dos cuentas de Free Edition** (recomendada) | Una para seguir la clase y otra, con otro correo, para tu proyecto | Avanzas el proyecto en paralelo, sesión por sesión |
| **Trial de Databricks** | Un workspace de prueba con más capacidad | Sus créditos duran poco: revisa las condiciones vigentes al crearlo |
| **Una sola cuenta** | Al final del curso borras el copiloto de la clase (`99_limpieza`) y construyes tu proyecto | No puedes avanzar en paralelo y te quedan solo los días de entrega |

Lo que se evalúa son tu repositorio y tus evidencias, no el workspace: usa el que te deje avanzar a tiempo.

## Qué debes construir

Ocho piezas obligatorias. Cada una corresponde a una sesión del curso.

1. **Ingesta e índice** (sesiones 8 a 10). Los 3 PDF en un volumen, las tablas bronze, silver y gold, y el índice
   de AI Search sincronizado. La ingesta ya viene lista en `src/ingesta/`, salvo la **creación del índice**: completa
   el `TODO` de `src/ingesta/04_indice` con el SDK de AI Search. Después córrela de una de dos formas, con el mismo
   código: el notebook `notebooks/01_ingesta` o el job `ingesta_documentos` del bundle (Deploy y ▶). Las dos valen;
   el job es la forma de producción y es el que despliegas en la pieza 8.
2. **Tablas y herramientas** (sesión 11). Las 7 tablas en Unity Catalog, con comentarios. Al menos **4 funciones de
   Unity Catalog** como herramientas, con descripciones claras; al menos **una en Python**.
3. **El agente** (sesión 12). Un `ResponsesAgent` con `predict_stream`, que usa tus herramientas y el índice
   (RAG con citas). Las instrucciones en el **Prompt Registry** y la memoria de la conversación en **Lakebase**.
4. **Despliegue** (sesión 12). El agente registrado en Unity Catalog y desplegado con `agents.deploy`.
5. **Evaluación** (sesiones 10 y 13). Dos partes:
   - **La recuperación:** las métricas de `src/evaluacion/recuperacion.py` (hit@k, MRR, recall, precision y NDCG)
     sobre **al menos 15 preguntas** (la semilla de 10 más 5 tuyas), comparando **dos configuraciones de búsqueda**
     sobre tu único índice: el modo (`ANN`, `FULL_TEXT` o `HYBRID`) o el número de resultados (k = 3 contra k = 5).
     No hace falta otro índice: Free Edition permite uno solo. Las métricas, registradas en un run de MLflow.
   - **Las respuestas:** un dataset de **al menos 25 casos** (la semilla de 15 más 10 tuyos), scorers de código,
     `Guidelines` y un juez LLM, y **dos versiones del agente** comparadas con el mismo dataset. Cada versión queda
     registrada en el Prompt Registry y en Unity Catalog, y anotada en tu bitácora de versiones.
6. **La App** (sesión 14). Una Databricks App que conversa con el endpoint en streaming y sabe qué asesor está
   usando el copiloto. El uso del modelo visible en la inference table o la usage table.
7. **Seguridad** (sesión 15). Al menos **un guardrail** sobre el model service del LLM (por ejemplo, datos
   personales) y **confirmación humana** antes de la acción de escritura. Una tabla que mapee tus riesgos a los
   componentes del DASF.
8. **Bundle** (sesión 14). El proyecto se despliega con `databricks bundle deploy` en los targets `dev` y `prod`.

## Tu hoja de ruta

Qué viene hecho, qué haces tú y cómo se evalúa cada pieza. Copia esta lista en tu README y marca cada casilla
cuando la termines: es lo mismo que voy a revisar.

| Pieza | Puntos | Viene hecho | Tú haces | Evidencia |
|---|---|---|---|---|
| 1 · Ingesta e índice | 10 | Las etapas de `src/ingesta/` (con pruebas), `01_ingesta`, el job y los 3 PDF | Crear el índice (`TODO` de `04_indice`), correr la ingesta y revisar que los chunks tengan sentido | `01_ingesta`, `s10_tablas_e_indice.png` |
| 2 · Tablas y herramientas | 15 | Los 7 CSV y `notebooks/00_setup`, que crea las tablas | Correr `00_setup`; diseñar, crear y probar tus funciones de Unity Catalog | `02_herramientas`, `s11_herramientas.png` |
| 3 · Agente | 15 | Nada: el copiloto de la clase ([smartdata-comercial-andes-agent](https://github.com/yaliagap/smartdata-comercial-andes-agent)) es tu referencia | Todo el agente | `src/agente/`, `s12_traza_agente.png` |
| 4 · Despliegue | 5 | `notebooks/00_identidad`, que crea la identidad del agente y su secret scope | Poner tus nombres en `00_identidad` y correrlo; registrar el agente en Unity Catalog y desplegarlo | `03_despliegue`, `s12_identidad.png`, `s12_endpoint_listo.png` |
| 5 · Evaluación | 20 | Las métricas de recuperación (`src/evaluacion/`, con pruebas) y las dos semillas | Ampliar las semillas, comparar configuraciones y versiones, explicar la mejora; llevar la bitácora de versiones | `04_evaluacion`, `s13_versiones.png`, `s13_metricas_recuperacion.png`, `s13_resultados_evaluacion.png`, `s13_comparacion_versiones.png` |
| 6 · App | 10 | Los requisitos mínimos en `app/README.md` | Toda la App, con la UI que prefieras; activar el monitoreo | `app/`, `05_monitoreo`, `s14_app_respondiendo.png`, `s14_uso_del_modelo.png` |
| 7 · Seguridad | 15 | Nada: la sesión 15 es tu referencia | Guardrail, confirmación humana y tabla del DASF | `06_guardrails`, `07_confirmacion`, `s15_guardrail.png`, `s15_confirmacion.png` |
| 8 · Bundle, README y evidencias | 10 | `databricks.yml` con los targets `dev` y `prod` | Sumar tus recursos, desplegar en `prod` y completar el README | `bundle_deploy.png` |

### Checklist

**1 · Ingesta e índice**
- [ ] Completé los `TODO` de `databricks.yml` (catálogo y endpoint de AI Search)
- [ ] Completé el `TODO` de `src/ingesta/04_indice`: el índice se crea o se sincroniza con el SDK de AI Search
- [ ] Corrí la ingesta con `notebooks/01_ingesta` o con el job `ingesta_documentos`, y terminó bien
- [ ] El índice está sincronizado y una búsqueda de prueba devuelve la sección correcta

**2 · Tablas y herramientas**
- [ ] Corrí `notebooks/00_setup` y las 7 tablas están en Unity Catalog
- [ ] En `02_herramientas` creé al menos 4 funciones de Unity Catalog, una en Python, con descripciones claras
- [ ] Cada función tiene un comentario que explica qué regla del negocio aplica y de qué PDF sale
- [ ] Probé cada función con los envíos de prueba y da lo mismo que los PDF

**3 · Agente**
- [ ] Es un `ResponsesAgent` con `predict_stream` que usa mis herramientas
- [ ] Busca en el índice y cita la sección de donde saca la respuesta
- [ ] Sus instrucciones están en el Prompt Registry
- [ ] Recuerda la conversación con la memoria en Lakebase

**4 · Despliegue**
- [ ] Puse mis nombres en `00_identidad` y lo corrí: mi proyecto de Lakebase, mi service principal y mi secret scope existen (`s12_identidad.png`)
- [ ] En `docs/` expliqué qué permisos tiene el service principal de mi agente y por qué los necesita
- [ ] Está registrado en Unity Catalog y desplegado con `agents.deploy` desde `03_despliegue`
- [ ] Las credenciales de su service principal están en el secret scope, no en el código

**5 · Evaluación**
- [ ] Agregué al menos 5 preguntas de recuperación, etiquetadas por sección
- [ ] Comparé dos configuraciones de búsqueda (modo o k) con `evaluar` y las registré en MLflow
- [ ] Mi dataset de respuestas tiene al menos 25 casos
- [ ] Tengo scorers de código, `Guidelines` y un juez LLM
- [ ] Comparé dos versiones del agente y expliqué qué cambió y por qué
- [ ] Tengo al menos dos versiones del prompt y dos del modelo, con `@champion` en la desplegada
- [ ] Mi README tiene la bitácora de versiones, una fila por versión

**6 · App**
- [ ] La App responde en streaming a través del endpoint del agente
- [ ] Envía el usuario autenticado en `custom_inputs`
- [ ] En `05_monitoreo` activé las trazas en producción y se ve el uso del modelo en la inference table o la usage table

**7 · Seguridad**
- [ ] En `06_guardrails` creé al menos un guardrail sobre el model service del LLM
- [ ] En `07_confirmacion` creé la tabla de reclamos y probé los dos caminos: el asesor aprueba y el reclamo queda
  registrado; el asesor rechaza y no se registra nada
- [ ] La App pide esa misma confirmación antes de registrar un reclamo
- [ ] Mapeé mis riesgos a los componentes del DASF en una tabla dentro de `docs/`

**8 · Bundle, README y evidencias**
- [ ] El proyecto se despliega con `databricks bundle deploy` en `dev` y en `prod`
- [ ] El README explica el caso, cómo se corre desde cero, mis decisiones y lo que aprendí
- [ ] Todas las capturas están en `evidencias/` con los nombres de su README
- [ ] Mis notebooks están comentados, corren de principio a fin y se subieron sin salidas

## Ideas de herramientas

Son un punto de partida: tú decides cuáles construir, cómo se llaman y qué reciben. El criterio es que resuelvan
una consulta real del asesor.

| Herramienta | Tipo | Para qué |
|---|---|---|
| Estado de un envío | SQL | Estado, ciudades, fechas e intentos de un tracking |
| Historial de un envío | SQL | Los eventos de un tracking, en orden |
| Cotizar un envío | Python | Zona, peso volumétrico y flete según el tarifario |
| Compensación por retraso | Python | Días hábiles de retraso y monto según la política |
| Envíos de un cliente | SQL | Los envíos de un remitente, sin exponer sus datos personales |
| Buscar en las políticas | AI Search | Las respuestas con los documentos, con citas |
| Registrar un reclamo | Escritura | La acción que necesita confirmación del asesor |

Las reglas para calcular tarifas y compensaciones están en los PDF; los montos de la semilla de evaluación te
sirven para comprobar que tus funciones dan lo mismo.

## Bitácora de versiones

Vas a iterar: cambiar el prompt, una herramienta o la configuración de búsqueda, y volver a evaluar. Databricks
guarda ese historial por ti, en el **Prompt Registry** y en las versiones del modelo en **Unity Catalog**. Lo que
falta es contarlo. Copia esta tabla en tu README y agrega una fila por cada versión que registres:

| Prompt | Modelo | Qué cambió | Por qué | Qué métrica movió |
|---|---|---|---|---|
| v1 | v1 | Primera versión | — | Línea base de `04_evaluacion` |
| v2 | v2 | Ejemplo: el agente pide el código de envío antes de buscar | Inventaba datos cuando faltaba el código | `Guidelines`: 0,70 → 0,95 |

Mínimo **dos versiones del prompt** y **dos versiones del modelo**, con el alias `@champion` en la que está
desplegada. Cada versión del prompt lleva un mensaje de commit que diga qué cambió. El endpoint no necesita
historial: `agents.deploy` deja solo la última versión para no gastar la cuota de Free Edition.

## Cómo medir la recuperación

Tu función de búsqueda devuelve las etiquetas `documento › sección` de los resultados, en orden. `evaluar` hace
el resto:

```python
import json
import sys

sys.path.append("../src/evaluacion")
from recuperacion import etiqueta, evaluar

preguntas = [json.loads(l) for l in open("../datos/evaluacion/recuperacion_rutas_del_sur.jsonl", encoding="utf-8")]


def buscar_hibrida(pregunta, k):
    filas = indice.similarity_search(query_text=pregunta, columns=["documento", "seccion"],
                                     num_results=k, query_type="HYBRID")["result"]["data_array"]
    return [etiqueta(fila[0], fila[1]) for fila in filas]


print(evaluar(preguntas, buscar_hibrida, k=5))
```

## Bonus

Suman hasta 15 puntos y no restan si no llegas.

| Bonus | Puntos |
|---|---|
| Un Genie space sobre tus tablas, usado como herramienta del agente | 5 |
| Monitoreo en producción: scorers que evalúan las trazas del endpoint | 5 |
| Las pruebas de `tests/` corriendo en GitHub Actions en cada pull request | 5 |

Para ir más allá con el CI: un job que corra la evaluación de recuperación contra tu índice y falle si el recall
baja de un umbral. Necesita credenciales de Databricks como secretos de GitHub, por eso no es obligatorio.

## Rúbrica

| Criterio | Puntos | Qué se mira |
|---|---|---|
| Ingesta e índice | 10 | Las tablas gold con chunks por sección; el índice sincronizado |
| Tablas y herramientas | 15 | Herramientas útiles y bien descritas; una en Python; resultados correctos |
| Agente | 15 | Elige bien sus herramientas, cita sus fuentes, usa Prompt Registry y memoria |
| Despliegue | 5 | El endpoint responde con el agente registrado en Unity Catalog |
| Evaluación | 20 | Recuperación (8): dos configuraciones de búsqueda comparadas con las métricas. Respuestas (12): hechos verificables, scorers adecuados, dos versiones registradas y comparadas, la bitácora y una mejora explicada |
| App | 10 | Streaming, identidad del asesor, uso del modelo visible |
| Seguridad | 15 | Guardrail funcionando, confirmación probada al aprobar y al rechazar, tabla del DASF |
| Bundle, README y evidencias | 10 | Se despliega con el bundle; el README se entiende; las evidencias prueban cada pieza |
| **Total** | **100** | **+ 15 de bonus** |

## Entrega

- **Tu repositorio**, creado desde esta plantilla con **Use this template**. Si es privado, dale acceso de lectura a
  tu profesor.
- **El README** completo: tu caso, cómo se corre desde cero, tus decisiones, la bitácora de versiones y lo que aprendiste.
- **Las evidencias** en `evidencias/`, con los nombres de su README.
- Tienes hasta **3 días después de la última sesión** para entregar. La fecha exacta la confirma tu profesor.

Al terminar, borra el endpoint del agente, la App y el índice de AI Search con el notebook `99_limpieza`: son los
recursos que más consumen de Free Edition.
