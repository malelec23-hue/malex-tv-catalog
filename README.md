# Malex TV Catalog

`catalog.json` contiene las fichas que muestra Malex Launcher. Cada objeto lleva el nombre, el código numérico oficial de AFTVnews y, si quieres, una descripción breve.

## Agregar o reemplazar una aplicación

1. Abre `catalog.json` y pulsa **Edit this file** (el lápiz).
2. Agrega o reemplaza objetos dentro de la lista:

```json
{
  "name": "Nombre de la aplicación",
  "description": "Descripción breve (opcional)",
  "code": "12345"
}
```

También puedes omitir `description` o dejarla vacía. El nombre y el código sí son obligatorios.

3. Si agregas varias fichas, sepáralas con una coma. Mantén las comillas y las llaves.
4. Pulsa **Commit changes** para guardar en `main`.
5. En Malex, abre **Catálogo** y pulsa **Actualizar**.

Al elegir **Descargar**, Malex resuelve el código con `https://aftv.news/<código>` y abre el destino en su navegador integrado. En MediaFire se pulsa automáticamente el botón estándar de descarga; en otros sitios se puede navegar con el control remoto. Android sigue pidiendo confirmación para instalar el APK.