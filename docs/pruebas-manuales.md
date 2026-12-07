# Registro de pruebas manuales

Dispositivo: Emulador Android Medium Phone (API 37.0, Android 17) y Microsoft Edge (web)  
Sistema operativo: Windows (versión 10.0.26300)  
Versión de Flutter: Flutter 3.50.2 (stable) · Dart 3.14.2  
Comandos ejecutados: `dart format lib test`, `flutter analyze`, `flutter test`, `flutter run`

> Las capturas están en `docs/capturas/`. Todas las pruebas se hicieron el 06/12/2026.

| Caso | Acción | Resultado esperado | Resultado real | Fecha | Evidencia |
|------|--------|--------------------|----------------|-------|-----------|
| M01 | Abrir instalación vacía | Ceros y mensajes claros; sin errores | Inicio mostró $0.00 en ingresos, gastos y balance con el mensaje "Todavía no hay movimientos en este mes". Historial y Presupuesto también mostraron su mensaje vacío. Sin errores. Aprobado. (Edge y emulador) | 06/12/2026 | `inicio-vacio.png`, `historial-vacio.png`, `presupuesto-vacio.png`, `entorno-emulador.png` |
| M02 | Registrar ingreso y gasto | Historial y resumen se actualizan | Registré un ingreso de $1500.00 y gastos de $85.00, $40.00 y $450.00. Inicio mostró ingresos $1500.00, gastos $575.00 y balance $925.00. Aprobado. (Edge) | 06/12/2026 | `inicio.png` |
| M03 | Introducir vacío, 0, -5, abc y 2.345 | Rechaza cantidades inválidas | Con campo vacío, 0, -5, abc y 2.345 mostró "Escribe una cantidad positiva con hasta 2 decimales" y no guardó. Con 12,50 sí guardó y quedó como 12.50. Aprobado. (Edge) | 06/12/2026 | `validacion-vacio.png`, `validacion-cero.png`, `validacion-negativo.png`, `validacion-texto.png`, `validacion-tres-decimales.png`, `coma-aceptada.png`, `coma-guardada.png` |
| M04 | Editar un gasto | Cambian importe y totales; no se duplica | Cambié Alimentación de $85.00 a $90.00. Los gastos pasaron a $580.00 y el balance a $920.00. Siguió habiendo un solo gasto de Alimentación. Aprobado. (Edge) | 06/12/2026 | `editar-gasto.png`, `confirmar-eliminar.png` |
| M05 | Cancelar y confirmar eliminación | Conserva al cancelar; borra al confirmar | Al cancelar, Transporte $40.00 se conservó y los totales no cambiaron. Al confirmar, Alimentación $90.00 desapareció: gastos $490.00 y balance $1010.00. Aprobado. (Edge) | 06/12/2026 | `cancelar-eliminar.png`, `cancelado-conserva.png`, `confirmar-eliminar.png`, `eliminado.png` |
| M06 | Filtrar por tipo, categoría y texto | Muestra solamente coincidencias del mes | Con "viv" mostró solo Vivienda. Con "viv" + gasto + Transporte mostró 0 resultados, por lo que los filtros se combinan. Aprobado. (Edge) | 06/12/2026 | `historial-busqueda.png`, `historial-filtros.png` |
| M07 | Añadir categoría y repetir su nombre | Guarda la primera; rechaza el duplicado | Creé "Mascotas". Al repetirla como "mascotas" apareció "La categoría ya existe." y no se duplicó. Mascotas aparece en el filtro de categoría. Aprobado. (Edge) | 06/12/2026 | `categoria-dialogo.png`, `categoria-repetida.png`, `categoria-duplicada.png`, `categoria-en-filtro.png` |
| M08 | Definir y superar presupuesto | Calcula disponible/exceso y avisa | Con presupuesto de $600.00 y gastos de $575.00 mostró disponible $25.00 y 95.8 % usado. Con un gasto temporal de $150.00 mostró Exceso $40.00, 106.7 % y "Has superado el presupuesto." sin bloquear el registro. Aprobado. (Edge) | 06/12/2026 | `presupuesto-dialogo.png`, `presupuesto.png`, `exceso-formulario.png`, `exceso-inicio.png`, `presupuesto-exceso.png` |
| M09 | Cambiar de mes y de año | No mezcla movimientos ni presupuestos | Noviembre 2026 mostró solo el gasto de $30.00. Diciembre 2027 y enero 2027 mostraron $0.00 y Presupuesto dijo "Aún no has definido un presupuesto para este mes", sin reutilizar el de $600.00. Aprobado. (Edge y emulador) | 06/12/2026 | `mes-noviembre.png`, `anio-2027.png`, `presupuesto-otro-mes.png` |
| M10 | Cerrar proceso y volver a abrir | Conserva movimientos, categoría y presupuesto | Cerré la app por completo desde las apps recientes y la volví a abrir. Los 4 movimientos, los totales ($1500.00, $575.00, $925.00) y el presupuesto de $600.00 seguían iguales. Aprobado. (Emulador) | 06/12/2026 | `persistencia-antes.png`, `persistencia-despues.png` |
| M11 | Activar modo avión y usar la aplicación | Permite consultar, crear, editar y eliminar | Con modo avión activo consulté los datos, creé un gasto de $58.00 (gastos $633.00), lo edité a $5.00 (gastos $580.00) y lo eliminé (gastos $575.00, balance $925.00). Aprobado. (Emulador) | 06/12/2026 | `avion-inicio.png`, `avion-formulario.png`, `avion-creado.png`, `avion-editar.png`, `avion-eliminar.png`, `avion-final.png` |
| M12 | Ver reportes sin gastos | Estado vacío; no divide entre cero | Reportes mostró "Registra un gasto para ver la gráfica" y todos los totales en $0.00 sin errores. Aprobado. (Edge) | 06/12/2026 | `reportes-vacio.png` |
| M13 | Abrir teclado en teléfono pequeño | Permite desplazarse hasta Guardar | Con el teclado numérico abierto el botón Guardar siguió visible. Se probó en el emulador Medium Phone, que no es un teléfono especialmente pequeño. (Emulador) | 06/12/2026 | `teclado.png` |
| M14 | Crear y editar con otra fecha | El registro aparece en el mes correspondiente | Creé un gasto con fecha 30/11/2026 y apareció en noviembre. Edité un gasto de Alimentación cambiando la fecha de 06/12/2026 a 04/01/2027 y pasó a aparecer en 2027-01. Aprobado. (Emulador) | 06/12/2026 | `mes-noviembre.png`, `editar-fecha-antes.png`, `editar-fecha.png`, `fecha-nuevo-mes.png` |

## Datos de prueba reproducibles

| Tipo | Categoría | Cantidad | Periodo |
|------|-----------|---------:|---------|
| Ingreso | Salario | 1500.00 | Mes elegido |
| Gasto | Alimentación | 85.00 | Mes elegido |
| Gasto | Transporte | 40.00 | Mes elegido |
| Gasto | Vivienda | 450.00 | Mes elegido |
| Gasto | Transporte | 30.00 | Mes anterior |

Resultados esperados antes de editar o eliminar:

- Ingresos: $1500.00
- Gastos del mes: $575.00
- Balance del mes: $925.00
- Presupuesto de $600.00: $25.00 disponibles, 95.8 % utilizado
- Alimentación 14.8 %, Transporte 7.0 %, Vivienda 78.3 %
- Gastos del mes anterior: $30.00; diferencia: $545.00
- Cambiar Alimentación de $85.00 a $90.00: gastos $580.00, balance $920.00
- Tras eliminar ese movimiento editado: gastos $490.00, balance $1010.00