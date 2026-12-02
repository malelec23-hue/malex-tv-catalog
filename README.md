# Malex TV Catalog

`catalog.json` contiene las fichas que muestra Malex Launcher.

## Agregar o reemplazar una aplicación

1. Abre `catalog.json` y pulsa **Edit this file** (el lápiz).
2. Agrega o reemplaza objetos dentro de la lista. Cada ficha necesita solo estos tres campos:

```json
{
  "name": "Nombre de la aplicación",
  "description": "Una descripción breve",
  "code": "CODIGO_DE_DESCARGA"
}
```

3. Si agregas varias fichas, sepáralas con una coma. Mantén las comillas y las llaves.
4. Pulsa **Commit changes** para guardar en `main`.
5. En Malex, abre **Catálogo** y pulsa **Actualizar**.

Los dos elementos actuales son ejemplos ficticios: sus códigos DEMO no descargan nada. Reemplázalos por aplicaciones y códigos de fuentes oficiales o que tengas autorización para distribuir. Escribe los códigos como texto entre comillas.