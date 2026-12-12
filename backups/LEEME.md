# Respaldos de datos Pewma

Esta carpeta recibe los respaldos JSON que exporta la app
(**Mi negocio → Exportar JSON** o el botón "Respaldar" de la app).

## Cómo funciona

1. En la app: **Mi negocio → Exportar JSON** → se descarga
   `pewma-respaldo-AAAA-MM-DD.json`
2. Guardá ese archivo acá con el nombre de la fecha, por ejemplo:
   `2026-12-11.json`
3. Subilo al repo **privado** de respaldos (ver `docs/GUIA-GITHUB.md`).

## Reglas

- El repo **público** (el de la app) NO debe contener datos reales:
  `.gitignore` ya bloquea `backups/*.json`.
- Los respaldos van a un repo **privado** separado (ej. `tu-usuario/pewma-backups`).
- Guardá al menos un respaldo por mes, y SIEMPRE uno antes de
  limpiar datos del navegador del teléfono.

## Contenido de un respaldo

Un `pewma-respaldo-*.json` incluye TODO: ajustes, clientes, presupuestos,
facturas, catálogo, materiales, cola de impresión, gastos y bitácora.

Para restaurar: **Mi negocio → Importar JSON** y elegir el archivo.
