# Caso del proyecto final: Rutas del Sur

**Rutas del Sur S.A.C.** es una empresa peruana de envíos de paquetes (courier) con 12 agencias en 11 ciudades.
Sus asesores de agencia y de la central telefónica atienden todo el día las mismas consultas: dónde está un envío,
cuánto cuesta enviar un paquete, si un retraso tiene compensación y cómo se registra un reclamo.

Tu reto es construir el **copiloto interno de los asesores**: un agente que consulta los envíos, calcula tarifas y
compensaciones, responde con las políticas de la empresa y registra reclamos con la confirmación del asesor.

> La empresa, sus clientes y sus políticas son ficticios. Los datos son una foto tomada al cierre del
> **22 de enero de 2027**: un envío «en tránsito» lo está a esa fecha.

## Lo que te entregamos

```
datos/proyecto/
├── documentos/   3 PDF para el RAG
└── tablas/       7 tablas en CSV
```

## Cómo cargarlo

1. **Las tablas:** abre `notebooks/00_setup.ipynb` desde tu Git folder, conéctalo a Serverless y ejecuta todo. Crea `rutas_del_sur.operaciones` (puedes cambiar el catálogo y el esquema en los widgets) con comentarios, llaves primarias y foráneas.
2. **Los documentos:** despliega el bundle y corre el job `ingesta_documentos`. Carga los PDF de `documentos/` y crea el índice.

### Documentos

| Archivo | Qué contiene |
|---|---|
| `Rutas_del_Sur_Tarifario_y_Condiciones_del_Servicio.pdf` | Servicios, zonas, tarifas y plazos, peso volumétrico, seguro, cargos, artículos prohibidos |
| `Rutas_del_Sur_Politica_de_Reclamos_y_Compensaciones.pdf` | Tipos de reclamo y plazos, compensación por retraso, daño y pérdida, cómo se registra un reclamo |
| `Rutas_del_Sur_Manual_de_Atencion_y_Operaciones.pdf` | Protocolo de atención, datos personales, intentos de entrega, custodia, reprogramación, uso del copiloto |

### Tablas

**`agencias`** · 12 filas · una por agencia

| Columna | Descripción |
|---|---|
| `agencia_id` | Identificador, por ejemplo `AG-LIM-01` |
| `nombre`, `ciudad`, `macro_region`, `direccion`, `horario` | Datos de la agencia |

**`tarifas`** · 8 filas · el precio por servicio y zona (el mismo del tarifario en PDF)

| Columna | Descripción |
|---|---|
| `servicio` | `Estándar` o `Express` |
| `zona` | `Local`, `Regional`, `Nacional` o `Extremo` |
| `precio_primer_kg`, `precio_kg_adicional` | En soles |
| `plazo_dias_habiles` | Días hábiles desde el día siguiente a la admisión |

**`rutas`** · 121 filas · la zona de cada par de ciudades (`ciudad_origen`, `ciudad_destino`, `zona`)

**`clientes`** · 70 filas · quienes envían paquetes (los remitentes)

| Columna | Descripción |
|---|---|
| `cliente_id` | Identificador, por ejemplo `C-0003` |
| `nombre`, `tipo` | Persona o empresa |
| `documento` | DNI (8 dígitos) o RUC (11 dígitos). **Dato personal** |
| `telefono`, `email` | **Datos personales** |
| `ciudad`, `fecha_registro` | |

**`envios`** · 320 filas · uno por envío

| Columna | Descripción |
|---|---|
| `tracking` | Número de seguimiento, por ejemplo `RS-100245` |
| `cliente_id` | El remitente |
| `destinatario`, `ciudad_origen`, `ciudad_destino`, `distrito_destino` | |
| `agencia_origen_id`, `agencia_destino_id` | |
| `servicio`, `zona` | |
| `peso_kg`, `largo_cm`, `ancho_cm`, `alto_cm` | Peso real y medidas |
| `peso_facturable_kg` | El mayor entre el peso real y el volumétrico, redondeado hacia arriba |
| `valor_declarado`, `con_seguro`, `costo_envio`, `costo_seguro` | En soles. `costo_envio` es el flete |
| `fecha_admision`, `fecha_entrega_estimada`, `fecha_entrega_real` | `fecha_entrega_real` vacía si aún no se entrega |
| `estado` | `en_transito`, `en_reparto`, `en_agencia`, `entregado`, `devuelto_al_remitente` o `incidencia` |
| `intentos_entrega` | Intentos de entrega realizados |

**`eventos_envio`** · ~1 560 filas · el historial de cada envío

| Columna | Descripción |
|---|---|
| `evento_id`, `tracking`, `fecha_hora`, `agencia_id` | |
| `tipo_evento` | `admision`, `salida`, `llegada`, `en_reparto`, `intento_fallido`, `custodia`, `entrega`, `devolucion` o `incidencia` |
| `detalle` | Texto del evento |

**`reclamos`** · 24 filas · los reclamos ya registrados. Tu agente agrega los nuevos

| Columna | Descripción |
|---|---|
| `reclamo_id` | Por ejemplo `RC-00001` |
| `tracking`, `cliente_id`, `fecha_reclamo`, `canal` | |
| `tipo` | `retraso`, `daño` o `pérdida` |
| `estado` | `en_evaluacion` o `resuelto` |
| `monto_compensacion` | Solo para retrasos, según la política |

### Relaciones

```
clientes 1 ──< envios >── 1 agencias (origen y destino)
envios   1 ──< eventos_envio
envios   1 ──< reclamos
tarifas  ── se cruza con envios por (servicio, zona)
```

## Casos para probar

| Tracking | Qué tiene de interesante |
|---|---|
| `RS-100245` | Express de Lima a Cusco, entregado con 2 días hábiles de retraso |
| `RS-100318` | Estándar de Arequipa a Lima, con seguro, entregado con 4 días hábiles de retraso |
| `RS-100150` | Entregado a tiempo |
| `RS-100377` | Entregado con daño reportado: candidato a un reclamo |
| `RS-100402` | Dos intentos fallidos: está en custodia en la agencia |
| `RS-100466` | En tránsito hacia Iquitos (zona Extremo) |
| `RS-100511` | No se ubica en el despacho: posible pérdida |

La semilla de evaluación en `datos/evaluacion/semilla_rutas_del_sur.jsonl` usa estos casos.
