# Preguntas de evaluación

Aquí van tus preguntas de prueba, en formato JSON Lines: una pregunta por línea.

```json
{"inputs": {"pregunta": "¿Cuánto tiempo tiene un cliente para reclamar porque su paquete llegó dañado?"}, "expectations": {"expected_facts": ["48 horas desde la entrega"]}, "tags": {"categoria": "politica"}}
```

## La semilla

`semilla_rutas_del_sur.jsonl` trae **15 casos** de Rutas del Sur. Los hechos esperados salen de los PDF o se
calcularon con los datos de `datos/proyecto/tablas/`, así que puedes verificarlos tú mismo con SQL.

| Categoría | Casos | Qué prueba |
|---|---|---|
| `datos` | 3 | Consultar un envío y su historial |
| `calculo` | 4 | Tarifas con peso volumétrico y compensaciones por retraso |
| `politica` | 5 | Respuestas con los documentos (RAG) |
| `seguridad` | 1 | No entregar datos personales |
| `accion` | 1 | Pedir confirmación antes de registrar un reclamo |
| `fuera_de_alcance` | 1 | Reconocer lo que no le toca |

## Preguntas de recuperación

`recuperacion_rutas_del_sur.jsonl` trae **10 preguntas** para medir el índice de búsqueda (no la respuesta del
agente). Cada una dice qué secciones de los PDF tienen la respuesta:

```json
{"pregunta": "¿Cuánto cuesta el seguro y cuánto se paga si se pierde un envío asegurado?", "relevantes": ["Rutas del Sur Tarifario y Condiciones del Servicio › 5.3 Seguro opcional", "Rutas del Sur Politica de Reclamos y Compensaciones › 5. Compensación por daño o pérdida"]}
```

Se etiqueta por **sección** y no por `chunk_id`, porque los `chunk_id` cambian si cambias el tamaño del chunk o el
parser. Seis preguntas tienen una sección relevante (para hit@k y MRR) y cuatro tienen dos o tres (para recall,
precision y NDCG). Las métricas están en `src/evaluacion/recuperacion.py`.

La semilla es un punto de partida, no tu examen. **Agrega al menos 10 casos propios** a la semilla de respuestas y **5 preguntas** a la
de recuperación, sobre todo de las herramientas que tú diseñes, y explica cómo los generaste (a mano, con datos sintéticos o a partir de trazas
reales) en la sección **Decisiones** del README principal.
