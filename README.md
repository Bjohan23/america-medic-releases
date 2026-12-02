# America Medic — Sistema de Citas · Instaladores

Este repositorio **solo contiene los instaladores** del Sistema de Citas de America Medic — Centro Médico.
El código fuente es privado.

## Descargar

➡️ **[Última versión](https://github.com/Bjohan23/america-medic-releases/releases/latest)**: descargue
`AmericaMedic-SistemaDeCitas-Setup-<versión>.exe` y ábralo. Se instala en unos segundos para el usuario
de Windows actual, sin pedir permisos de administrador, y crea el acceso directo en el escritorio.

## Actualizaciones automáticas

La aplicación instalada consulta este repositorio al abrir y cada 4 horas. Cuando hay una versión nueva
muestra **"Actualización disponible"**: con **Actualizar** y luego **Reiniciar y actualizar** se descarga,
se hace una copia de seguridad de la base de datos y se instala sola. Los datos se conservan
(`%APPDATA%\Sistema de Citas\datos`).

## Para quien publica versiones

- Cada versión es un *release* con la etiqueta `vX.Y.Z` y tres archivos:
  `AmericaMedic-SistemaDeCitas-Setup-X.Y.Z.exe`, su `.blockmap` y `latest.yml`.
- **No borre ni edite `latest.yml`** de la última versión: es lo que leen las instalaciones para saber
  si hay una actualización.
- Se publican desde el repositorio del código con `npm run release` o con la acción
  "Publicar versión" de GitHub Actions (ver el README del código).
