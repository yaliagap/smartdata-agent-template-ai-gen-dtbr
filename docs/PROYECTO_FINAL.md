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

## Qué debes construir

Ocho piezas obligatorias. Cada una corresponde a una sesión del curso.

1. **Ingesta e índice** (sesiones 8 a 10). Los 3 PDF en un volumen, las tablas bronze, silver y gold, y el índice
   de AI Search sincronizado. El job `ingesta_documentos` ya viene listo: configúralo y córrelo.
2. **Tablas y herramientas** (sesión 11). Las 7 tablas en Unity Catalog, con comentarios. Al menos **4 funciones de
   Unity Catalog** como herramientas, con descripciones claras; al menos **una en Python**.
3. **El agente** (sesión 12). Un `ResponsesAgent` con `predict_stream`, que usa tus herramientas y el índice
   (RAG con citas). Las instrucciones en el **Prompt Registry** y la memoria de la conversación en **Lakebase**.
4. **Despliegue** (sesión 12). El agente registrado en Unity Catalog y desplegado con `agents.deploy`.
5. **Evaluación** (sesiones 10 y 13). Dos partes:
   - **La recuperación:** las métricas de `src/evaluacion/recuperacion.py` (hit@k, MRR, recall, precision y NDCG)
     sobre **al menos 15 preguntas** (la semilla de 10 más 5 tuyas), comparando **dos configuraciones** del índice:
     ANN contra HYBRID, k = 3 contra k = 5 o chunks de distinto tamaño. Las métricas, registradas en un run de MLflow.
   - **Las respuestas:** un dataset de **al menos 25 casos** (la semilla de 15 más 10 tuyos), scorers de código,
     `Guidelines` y un juez LLM, y **dos versiones del agente** comparadas con el mismo dataset.
6. **La App** (sesión 14). Una Databricks App que conversa con el endpoint en streaming y sabe qué asesor está
   usando el copiloto. El uso del modelo visible en la inference table o la usage table.
7. **Seguridad** (sesión 15). Al menos **un guardrail** sobre el model service del LLM (por ejemplo, datos
   personales) y **confirmación humana** antes de la acción de escritura. Una tabla que mapee tus riesgos a los
   componentes del DASF.
8. **Bundle** (sesión 14). El proyecto se despliega con `databricks bundle deploy` en los targets `dev` y `prod`.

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
| Evaluación | 20 | Recuperación (8): dos configuraciones del índice comparadas con las métricas. Respuestas (12): hechos verificables, scorers adecuados, dos versiones comparadas y una mejora explicada |
| App | 10 | Streaming, identidad del asesor, uso del modelo visible |
| Seguridad | 15 | Guardrail funcionando, confirmación antes de escribir, tabla del DASF |
| Bundle, README y evidencias | 10 | Se despliega con el bundle; el README se entiende; las evidencias prueban cada pieza |
| **Total** | **100** | **+ 15 de bonus** |

## Entrega

- **Tu repositorio**, creado desde esta plantilla con **Use this template**. Si es privado, dale acceso de lectura a
  tu profesor.
- **El README** completo: tu caso, cómo se corre desde cero, tus decisiones y lo que aprendiste.
- **Las evidencias** en `evidencias/`, con los nombres de su README.
- La fecha de entrega la indica tu profesor.

Al terminar, borra el endpoint del agente, la App y el índice de AI Search con el notebook `99_limpieza`: son los
recursos que más consumen de Free Edition.
