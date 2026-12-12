# Pewma — Facturación y Gestión para Talleres de Impresión 3D

![Pewma](assets/img/icono-pewma.svg)

App de gestión para emprendimientos de impresión 3D: clientes, presupuestos,
facturación, costos de impresión (filamento, luz, amortización de la máquina),
cola de impresión y gastos. Todo en un solo archivo HTML, sin servidor,
sin cuentas, 100% privada.

- **100% offline**: los datos viven en el navegador (localStorage) y la app
  funciona sin internet gracias al service worker.
- **Presupuestos en PDF + WhatsApp**: genera el PDF con tu marca y
  compartilo directo desde el celular.
- **Instalable** (PWA): en Android/PC se instala como app con ícono propio.
- **Un solo archivo**: la app completa es `index.html` (~108 KB); los demás
  archivos son íconos y configuración de PWA.

## Cómo usar

Opción rápida: abrí `index.html` con doble clic y ya funciona.

Como app instalable: publicá este repo en GitHub Pages (el workflow
`.github/workflows/deploy-pages.yml` lo hace automático en cada push) o
arrastrá la carpeta a https://app.netlify.com/drop.

## Estructura del repositorio

```
├── index.html                 # LA APP completa (todo el código va acá)
├── sw.js                      # service worker (uso offline)
├── manifest.json              # metadatos PWA (nombre, íconos, colores)
├── assets/img/                # íconos, favicon y arte del logo
├── backups/                   # respaldos JSON (ver backups/LEEME.md)
├── docs/
│   ├── GUIA-GITHUB.md         # guía paso a paso para publicar y respaldar
│   └── PLAN-DE-NEGOCIO.md     # análisis de costos y estrategia Pewma
└── .github/workflows/
    └── deploy-pages.yml       # publicación automática en GitHub Pages
```

## Respaldos de datos

Los datos (clientes, facturas, presupuestos) viven en el navegador, no en
GitHub. Respaldo manual desde la app: **Mi negocio → Exportar JSON** →
guardar en `backups/` del repo **privado** de respaldos. Detalle completo
en [`docs/GUIA-GITHUB.md`](docs/GUIA-GITHUB.md).

## Configuración del taller

Ajustes → Mi negocio: nombre del emprendimiento, datos fiscales,
condiciones de pago, perfil de la impresora (modelo, consumo kWh, precio,
horas de amortización) y costo por hora. La app calcula costos y precios
con esos parámetros.

## Licencia

Uso personal del emprendimiento Pewma. Todos los derechos reservados.
