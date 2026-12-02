# Malex TV Catalog

`catalog.json` contiene las fichas visibles en Malex Launcher: solo nombre, descripción breve y código numérico de 5 o 6 dígitos.

`downloads.json` resuelve cada código a un enlace HTTPS directo de un APK. Malex usa el DownloadManager de Android; al terminar, el usuario abre la notificación y confirma la instalación en Android.

## Agregar una aplicación

1. Agrega una ficha en `catalog.json`:

```json
{
  "name": "Nombre de la aplicación",
  "description": "Descripción breve",
  "code": "12345"
}
```

2. Agrega el mismo código y la URL directa del APK en `downloads.json`:

```json
{
  "12345": "https://servidor-autorizado.example/ruta/app.apk"
}
```

3. Guarda los cambios con **Commit changes** en `main`. En Malex, abre **Catálogo** y pulsa **Actualizar**.

Los códigos `900001` y `900002` del catálogo son ficticios y no tienen enlace asociado. Usa solo APKs y fuentes que tengas autorización para distribuir. Se requieren enlaces HTTPS directos al archivo; páginas intermedias de MediaFire, Mega, CAPTCHA o anuncios no son compatibles con descarga automática.