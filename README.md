# Malex TV Catalog

`catalog.json` contiene las fichas que muestra Malex Launcher. Cada objeto lleva solo el nombre, una descripción breve y el código numérico oficial de AFTVnews.

## Agregar o reemplazar una aplicación

1. Abre `catalog.json` y pulsa **Edit this file** (el lápiz).
2. Agrega o reemplaza objetos dentro de la lista:

```json
{
  "name": "Nombre de la aplicación",
  "description": "Descripción breve",
  "code": "12345"
}
```

3. Si agregas varias fichas, sepáralas con una coma. Mantén las comillas y las llaves.
4. Pulsa **Commit changes** para guardar en `main`.
5. En Malex, abre **Catálogo** y pulsa **Actualizar**.

Al tocar **Descargar**, Malex resuelve automáticamente el código mediante `https://aftv.news/<código>` y descarga desde el destino HTTPS que publica AFTVnews. Los códigos de ejemplo actuales son ficticios y no existen. Enlaces que llevan a páginas intermedias de hosting pueden requerir interacción manual; Android siempre solicita confirmación para instalar un APK.