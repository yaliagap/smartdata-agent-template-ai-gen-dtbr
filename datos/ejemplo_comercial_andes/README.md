# Datos del ejemplo de clase: Comercial Andes

Los tres documentos que usa el profesor en las sesiones 12 a 15 para construir el copiloto de tienda.
Te sirven para seguir la clase con tu propio repositorio.

| Archivo | Qué contiene |
|---|---|
| `Comercial_Andes_Manual_del_Colaborador.pdf` | Ingreso, jornada, conducta y beneficios |
| `Comercial_Andes_Politica_de_Devoluciones_y_Garantias.pdf` | Plazos de devolución y cambio, garantías |
| `Comercial_Andes_Politica_de_Vacaciones_y_Permisos.pdf` | Vacaciones y permisos |

Las tablas de la tienda (tiendas, productos, stock, clientes, pedidos y colaboradores) las crea
`preparar_tablas.ipynb`: ábrelo desde tu Git folder, conéctalo a Serverless y ejecuta todo. Es el mismo notebook
de preparación de la sesión 11. No vienen como CSV porque las fechas se calculan desde el día en que lo corres:
así los casos de la clase (por ejemplo, el pedido P-1024 dentro del plazo de devolución) nunca vencen.

Para cargar estos documentos con la ingesta del bundle, cambia la carpeta de datos al desplegar:

```bash
databricks bundle deploy --var carpeta_datos=datos/ejemplo_comercial_andes
```

Para tu proyecto final usa `datos/proyecto/` (el valor por defecto).
