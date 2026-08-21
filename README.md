# FMR Staff — APK

Descargas públicas del APK de **FMR Staff** (Follow My Race).

El código de la app vive en el repo privado `follow-my-race` (`staff-app/`). Este repo solo sirve releases para instalar.

## Descargar siempre la última versión

[fmr-staff.apk](https://github.com/transcordilleras/fmr-staff-apk/releases/latest/download/fmr-staff.apk)

Ese enlace (`/releases/latest/download/fmr-staff.apk`) es estable: el QR del README de `staff-app` apunta aquí y **no hay que regenerarlo** al publicar una versión nueva.

## Publicar una versión nueva

1. Genera el APK (EAS o local) en `staff-app`.
2. Renombra el artefacto a `fmr-staff.apk` (mismo nombre siempre).
3. Crea un release en este repo con tag semver (`v1.0.1`, etc.) y sube `fmr-staff.apk` como asset.

```bash
gh release create vX.Y.Z ./fmr-staff.apk \
  -R transcordilleras/fmr-staff-apk \
  --title "FMR Staff vX.Y.Z" \
  --notes "APK de staff para tracking.transcordilleras.cc"
```

En Android puede hacer falta permitir instalación desde fuentes desconocidas.
