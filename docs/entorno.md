# Entorno de desarrollo

## Versiones

Salida de `flutter --version`:

```
Flutter 3.50.2 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 7ba05ddf9b (2 days ago) • 2026-12-04 15:16:04 -0800
Engine • hash 30b324ad2b91dcbebcffcb12b29235730e06170e (revision 243fd89367) (4 days ago) • 2026-12-02 22:13:26.000Z
Tools • Dart 3.14.2 • DevTools 2.61.0
```

## Estado del entorno

Salida de `flutter doctor`: Flutter, Windows, Android toolchain, dispositivos
conectados y recursos de red sin problemas. Chrome y Visual Studio aparecen
con X porque no se usan en este proyecto: la app se probó en Microsoft Edge
y en el emulador Android.

## Dispositivo usado

Emulador Android Medium Phone (API 37.0, Android 17) y Microsoft Edge (web).

## Capturas

- App inicial funcionando: `capturas/entorno-emulador.png`
- Emulador creado en Android Studio: `capturas/emulador-creado.png`
- Resultado de `flutter doctor`: `capturas/flutter-doctor.png`
- Resultado de `dart format`, `flutter analyze` y `flutter test`: `capturas/dart-format.png`, `capturas/analyze-test-version.png`