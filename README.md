# Actualizaciones de Lazo250

Este repositorio público contiene únicamente las versiones descargables de la aplicación. El código fuente y los archivos de configuración permanecen fuera de aquí.

## Descargar

Abre la [última versión](https://github.com/Zahiraga/lazo250-updates/releases/latest) y descarga el archivo `.apk` adjunto. En la app también puedes entrar a **Ajustes → Buscar actualización**. Android te pedirá confirmar la instalación; Lazo250 no instala archivos automáticamente.

## Publicar otra versión

1. Incrementa `versionCode` y `versionName` en la app.
2. Compila el APK con la **misma firma** que la versión instalada en los teléfonos. Las versiones actuales son APK de depuración firmados en la misma máquina.
3. Crea una publicación estable en este repositorio con la etiqueta `v` seguida de `versionName` (por ejemplo, `v1.9`) y adjunta el APK.
4. Comprueba que la publicación aparece en `releases/latest` y que incluye el archivo `.apk`.

La búsqueda automática de nuevas versiones es periódica y Android puede aplazarla. El botón de Ajustes permite consultar en cualquier momento.
