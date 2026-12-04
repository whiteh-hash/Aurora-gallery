<div align="center">

<img src="docs/logo.svg" width="128" alt="Aurora Gallery"/>

# Aurora Gallery

**Galería nativa para Android con limpieza automática de metadatos de IA**

[![Android CI](https://github.com/whiteh-hash/aurora-gallery/actions/workflows/android-ci.yml/badge.svg)](https://github.com/whiteh-hash/aurora-gallery/actions/workflows/android-ci.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=android&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

</div>

## ¿Qué es?

Aurora Gallery es una **aplicación Android 100% nativa** (Kotlin + Jetpack Compose, sin WebView ni tecnologías web) que funciona como galería de fotos y, al guardar cualquier imagen, **elimina automáticamente todos los metadatos que pueden revelar que fue generada o editada con IA**: EXIF, XMP, IPTC, recursos de Photoshop, datos multi-picture (MPF) y las **C2PA Content Credentials** (el estándar de procedencia que incorporan herramientas como DALL·E, Stable Diffusion o Firefly).

## Características

- **Aplicación nativa real**: Kotlin 2.0, Jetpack Compose con Material 3, tema claro/oscuro automático.
- **Limpieza de metadatos al guardar**: reescritura a nivel de bytes que conserva píxeles y calidad originales.
- **Fallback garantizado**: si el archivo está corrupto o la verificación falla, se recodifica por completo (píxeles limpios, cero metadatos).
- **Estructura de galería automática**: crea las carpetas estándar en `Pictures/AuroraGallery/` sin permisos de almacenamiento (MediaStore, Android 8+).
- **Logo dibujado por Canvas**: el logotipo se genera 100% por código (Compose Canvas en la app, SVG vectorial en el repositorio).
- **Demo integrada**: genera una imagen de prueba con metadatos de IA falsos inyectados (EXIF "DALL·E 3", XMP "Stable Diffusion XL", APP11 C2PA) y muestra en pantalla exactamente qué bloques fueron eliminados.
- **CI con GitHub Actions**: cada push ejecuta pruebas unitarias y compila los APK debug y release; los APK quedan como artefactos descargables.

## Qué se elimina al guardar

| Formato | Metadatos eliminados | Se conserva |
|---|---|---|
| JPEG | APP1 (EXIF + XMP + XMP extendido), APP2 (ICC/MPF), **APP11 (C2PA/JUMBF)**, APP13 (IPTC/Photoshop), APP14 (Adobe), COM, datos ocultos tras EOI | APP0 (JFIF), DQT, SOF, DHT, DRI, píxeles |
| PNG | tEXt, zTXt, iTXt (XMP), eXIf, **caBX (C2PA)**, iCCP | IHDR, PLTE, IDAT, IEND, píxeles |
| Otros | Recodificación completa desde los píxeles (sin metadatos posibles) | Píxeles |

## Estructura de carpetas que crea la app

```
Pictures/
└── AuroraGallery/
    ├── Photos/        # imágenes normales importadas
    ├── AI_Generated/  # imágenes generadas por IA (sanitizadas)
    └── Designs/       # diseños y ediciones
```

## Arquitectura

| Archivo | Responsabilidad |
|---|---|
| `data/MetadataSanitizer.kt` | Eliminación de EXIF/XMP/IPTC/C2PA a nivel de bytes, con verificación y fallback |
| `data/ImageSaver.kt` | Guardado vía MediaStore con carpetas automáticas e `IS_PENDING` |
| `data/GalleryRepository.kt` | Lectura de la galería agrupada por carpeta |
| `data/DemoImageFactory.kt` | Generador de imagen demo con metadatos de IA inyectados |
| `ui/AuroraLogo.kt` | Logo dibujado por Canvas (gradiente aurora, 6 aspas, núcleo) |
| `ui/GalleryScreen.kt` | Interfaz completa: barra, chips de carpeta, rejilla, diálogos, snackbar |
| `ui/Theme.kt` | Tema Material 3 claro/oscuro |
| `app/src/test/…/MetadataSanitizerTest.kt` | Pruebas unitarias del sanitizador |

## Construir

### CI (automático)

Cada push a `main` dispara [Android CI](.github/workflows/android-ci.yml): pruebas unitarias + APK debug + APK release. Los APK se descargan en **Actions → último run → Artifacts**.

### Local

```bash
gradle wrapper --gradle-version 8.7   # genera el wrapper una sola vez
./gradlew :app:testDebugUnitTest      # pruebas del sanitizador
./gradlew :app:assembleDebug          # APK debug
```

Requisitos: JDK 17, Android SDK 34.

## Licencia

MIT — ver [LICENSE](LICENSE).
