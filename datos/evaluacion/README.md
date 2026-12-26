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

La semilla es un punto de partida, no tu examen. **Agrega al menos 10 casos propios**, sobre todo de las
herramientas que tú diseñes, y explica cómo los generaste (a mano, con datos sintéticos o a partir de trazas
reales) en la sección **Decisiones** del README principal.
