# Datos del ejemplo de clase: Comercial Andes

Los tres documentos que usa el profesor en las sesiones 12 a 15 para construir el copiloto de tienda.
Te sirven para seguir la clase con tu propio repositorio.

| Archivo | Qué contiene |
|---|---|
| `Comercial_Andes_Manual_del_Colaborador.pdf` | Ingreso, jornada, conducta y beneficios |
| `Comercial_Andes_Politica_de_Devoluciones_y_Garantias.pdf` | Plazos de devolución y cambio, garantías |
| `Comercial_Andes_Politica_de_Vacaciones_y_Permisos.pdf` | Vacaciones y permisos |

Las tablas de la tienda (tiendas, productos, pedidos y colaboradores) no están aquí: las crea el notebook de
preparación de la sesión 11, con fechas calculadas desde el día en que lo corres.

Para cargar estos documentos con la ingesta del bundle, cambia la carpeta de datos al desplegar:

```bash
databricks bundle deploy --var carpeta_datos=datos/ejemplo_comercial_andes
```

Para tu proyecto final usa `datos/proyecto/` (el valor por defecto).
