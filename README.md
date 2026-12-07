# Mis finanzas

**Autora:** Yareliz Catalán (GitHub: [YarelizCV](https://github.com/YarelizCV))  

**Curso:** COMP2850 MOBILE COMPUTING SECCION 67609 

**Propósito:** aplicación móvil local para registrar ingresos y gastos, consultar movimientos, definir un presupuesto mensual y ver reportes por categoría. Los datos se guardan en el dispositivo con Hive.

## Funciones y reglas de negocio

- Inicio, Historial, Presupuesto y Reportes, más un formulario para crear/editar movimientos.
- Una sola moneda (USD). Importes positivos con hasta 2 decimales; coma o punto como separador decimal; sin separadores de miles.
- El dinero se guarda como enteros en centavos ($12.35 → 1235).
- El importe siempre es positivo; el tipo (ingreso/gasto) determina su efecto.
- El balance es el del mes (ingresos − gastos).
- El presupuesto limita los gastos; al superarlo la app avisa y permite seguir registrando.
- El selector de mes afecta las cuatro secciones; los filtros solo afectan el historial.
- Categorías: se pueden añadir, pero no renombrar ni eliminar. "Todas" es nombre reservado.
- Confirmación antes de eliminar; la edición conserva el identificador.
- Funciona sin conexión.

## Versiones y plataforma probada

- Flutter: 3.50.2 (stable)
- Dart: 3.14.2
- Dispositivo/plataforma: Emulador Android (Medium Phone, API 37) y Microsoft Edge (web), en Windows

## Instalación desde un clon limpio

```bash
git clone https://github.com/YarelizCV/finanzas-personales-flutter-hive.git
cd finanzas-personales-flutter-hive
flutter pub get
flutter run
```

## Estructura

```
lib/
  main.dart            inicialización de Hive y arranque
  domain.dart          modelo Movement y cálculos puros (centavos, totales)
  store.dart           FinanceStore: repositorio sobre Hive
  home.dart            pantallas: inicio, historial, presupuesto, reportes
  movement_form.dart   formulario de crear/editar
test/                  pruebas de dominio, almacenamiento y widgets
docs/                  entorno, pruebas manuales, reflexión y capturas
```

Cajas Hive:

| Caja | Contenido |
|------|-----------|
| `movements_v1` | claves enteras autogeneradas → mapas de movimientos |
| `settings_v1` | `categories` → lista de texto; `budget:AAAA-MM` → centavos |

## Verificación

```bash
dart format lib test
flutter analyze
flutter test
```

Resultados reales:

![dart format](docs/capturas/dart-format.png)

![analyze, test y versión](docs/capturas/analyze-test-version.png)

## Capturas
![Inicio](docs/capturas/inicio.png)

![Formulario](docs/capturas/formulario.png)

![Historial](docs/capturas/historial-filtros.png)

![Presupuesto](docs/capturas/presupuesto.png)

![Reportes](docs/capturas/reportes.png)

## Documentación

- [Entorno de desarrollo](docs/entorno.md)
- [Pruebas manuales (M01 a M14, todas aprobadas)](docs/pruebas-manuales.md)
- [Reflexión](docs/reflexion.md)

## Limitaciones y mejoras futuras

- Sin sincronización ni respaldo: los datos viven solo en el dispositivo y se pierden si se desinstala la app.
- Una sola moneda (USD); las categorías se pueden añadir, pero no renombrar ni eliminar.
- En Edge, `flutter run -d edge` usa un perfil temporal y no conserva los datos entre ejecuciones; la persistencia se comprobó en el emulador.
- El caso M13 se probó en el emulador Medium Phone, que no es un teléfono especialmente pequeño.
- Mejoras posibles: exportar CSV, gastos recurrentes y múltiples cuentas.

## Créditos y fuentes

Código de referencia del tutorial del curso "Tutorial de finanzas personales con Flutter y Hive".

Ayuda de IA: usé Claude para generar el código de la app a partir de las instrucciones del archivo pdf y para preparar plantillas de documentación y el guion del video. Yo ejecuté la app en el emulador y en Edge, hice las pruebas manuales y las capturas, y escribí la reflexión con mis propias palabras.

## Entrega

- Video: https://youtu.be/v1S3sa7EVUs
- Etiqueta: `v1.0.0`
