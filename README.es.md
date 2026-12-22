🇺🇸 [English](README.md) | 🇪🇸 Español

# Caso TRIBUTO: sistema de punto de venta y gestión para restaurantes

> *EN: Case study — point-of-sale and management system for restaurants built on Odoo Community 19.0 with custom modules: table service, kitchen tickets, kitchen display screen (KDS), bill splitting, payments and cash register closing, plus recipes with cost per dish, management reports and accounting (Python, JavaScript, PostgreSQL, OCA modules, Claude Code).*

**Sistema que actualmente comercializo para restaurantes: punto de venta y gestión con la marca del local. Cubre la operación diaria (mesas, pedidos, cocina, cobros y cierre de caja) y la parte administrativa (recetas, inventario, costos, reportes y contabilidad), adaptado a Bolivia.**

![Odoo](https://img.shields.io/badge/Odoo%20Community%2019.0-714B67?style=flat-square&logo=odoo&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![OCA](https://img.shields.io/badge/OCA%20modules-6A1B9A?style=flat-square) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white)

> **Nota:** demostración preparada para TRIBUTO, un restaurante de Santa Cruz de la Sierra, Bolivia (diciembre de 2026). Usa la carta pública del restaurante y datos de ejemplo: precios, recetas, costos, proveedores y ventas son de ejemplo. Este repositorio documenta el caso sin código fuente, credenciales ni datos internos. El sistema es un producto comercial que actualmente comercializo, por eso no se publica su código fuente.

---

## Problema

- Un restaurante mediano en Bolivia lleva el punto de venta y la contabilidad en dos sistemas separados, con trabajo manual para pasar datos de uno a otro.
- La operación necesita mesas, meseros, comandas, división de cuenta, cobro y cierre de caja en un solo flujo que el personal pueda usar en una tablet.
- La administración necesita conocer el costo y el margen de cada plato, los movimientos de inventario y las ventas por turno, mesero y producto, sin rehacer los reportes a mano.
- La solución debía ajustarse a las reglas de Bolivia (bolivianos, IVA incluido en los precios, libros IVA) y poder reutilizarse en otros restaurantes, dejando los datos y reglas de cada local en la configuración y no fijos en el código.

## Solución

- **Punto de venta para restaurantes** con plano de mesas de barra y salón, pedidos por mesa, opciones para comer en el local, llevar y delivery, e ingreso del personal con PIN.
- **Pantalla de cocina (KDS):** las comandas de mesas y mostrador llegan a la pantalla de cocina, con estados y anulaciones.
- **División de cuenta y traslado de mesa**, cobro en efectivo, tarjeta y QR, y **cierre de caja** por medio de pago.
- **Marca propia:** el logo, los colores y las imágenes del restaurante reemplazan la marca de Odoo en el ingreso, el punto de venta, los recibos y la pantalla del cliente.
- **Recetas y subrecetas** (por lotes o al momento) con **costo y margen por plato**; cada venta descuenta los insumos del inventario.
- **Configuración para Bolivia:** formato de bolivianos, IVA incluido en ventas y compras, y costo promedio.
- **Reportes de administración:** ventas y utilidad, cobros, compras, libros IVA, asientos y kárdex valorado, exportables a PDF y Excel.
- **Contabilidad:** libros, estados financieros y activos sobre módulos de la comunidad OCA, con inventario permanente.
- **Menús simplificados** que ocultan lo que el restaurante no usa, y **ayuda en pantalla** que explica cada botón de la caja.
- **Producto reutilizable:** los datos propios del restaurante (carta, imágenes, colores) están en un módulo de demostración aparte, así que adaptar el sistema a otro restaurante consiste en copiar ese módulo y cambiar sus datos.

## Arquitectura y módulos

```mermaid
flowchart LR
    subgraph POS["Punto de venta"]
        M["Mesas<br/>barra · salón"] --> O["Pedidos y<br/>comandas"]
        O --> K["Pantalla de cocina<br/>(KDS)"]
        O --> P["División de cuenta<br/>efectivo · tarjeta · QR"]
        P --> C["Cierre de caja"]
    end
    subgraph BACK["Administración"]
        R["Recetas y subrecetas<br/>costo por plato"] --> I["Inventario y<br/>compras"]
        I --> REP["Reportes de administración<br/>PDF · Excel"]
        REP --> ACC["Contabilidad<br/>libros · estados financieros"]
    end
    P -->|"la venta descuenta<br/>los insumos de la receta"| I
    BR["Marca propia · menús simplificados · ayuda en pantalla"] --- POS
```

| Módulo propio | Qué agrega |
|---|---|
| Configuración Bolivia | Bolivianos, IVA incluido en ventas y compras, costo promedio |
| Marca propia | Logo y nombre del restaurante en lugar de Odoo, ingreso con foto, recibos con la marca |
| Recetas y subrecetas | Subrecetas por lotes o al momento, costo y margen por plato |
| Pantalla de cocina | Comandas de mesas y mostrador en pantalla |
| Reportes de administración | Ventas, cobros, compras, libros IVA, asientos, kárdex valorado; PDF y Excel |
| Contabilidad | Libros, estados financieros y activos (módulos OCA); inventario permanente |
| Menús simples | Oculta los menús que no se usan; el permiso «Menús avanzados» los devuelve |
| Ayuda en pantalla | Explica cada botón de la caja al pasar el mouse y corrige textos confusos |
| Demostración TRIBUTO | Marca y carta del restaurante, con precios, recetas y ventas de ejemplo |
| Datos de ejemplo | Restaurante ficticio para demostraciones genéricas |

## Capturas

Entorno de demostración con datos de ejemplo.

| Mesas de la barra | Mesas del salón |
|---|---|
| ![Mesas de la barra](docs/capturas/01-barra.jpg) | ![Mesas del salón](docs/capturas/02-salon.jpg) |

| Pedido en la mesa 3 | División de cuenta |
|---|---|
| ![Pedido en la mesa 3](docs/capturas/03-pedido-mesa3.jpg) | ![División de cuenta](docs/capturas/05-dividir-cuenta.jpg) |

| Recibo, pago en efectivo | Recibo, pago por QR (simulado) |
|---|---|
| ![Recibo en efectivo](docs/capturas/07-recibo-efectivo.jpg) | ![Recibo QR simulado](docs/capturas/06-recibo-qr.jpg) |

| Pantalla de cocina | Cierre de caja |
|---|---|
| ![Pantalla de cocina](docs/capturas/08-cocina.jpg) | ![Cierre de caja](docs/capturas/09-cierre-caja.jpg) |

## Resultados y estado actual

- **Demostración funcional** que cubre el flujo completo: abrir una mesa, tomar el pedido, enviar la comanda a cocina, dividir la cuenta, cobrar y cerrar la caja.
- **55 pruebas automáticas** en los módulos propios (comandas, división de cuenta, recetas y costos, configuración Bolivia, reportes, contabilidad, marca y demostración TRIBUTO).
- Cada módulo se verifica en orden: instalación en una base limpia, pruebas automáticas, revisión del log de Odoo y recorrido en el navegador.
- **Simulado:** el pago por QR y las facturas que aparecen en la demostración (marcadas como simuladas en los reportes).
- **Planificado o pendiente:** la facturación en línea por el SIAT mediante un proveedor autorizado, la integración de delivery con PedidosYa y el puente con el sistema contable NITRO.
- Resultados de negocio: **pendientes**. El sistema está en etapa de demostración y comercialización.

## Mi rol

Análisis de los procesos del restaurante, diseño del producto, desarrollo de los módulos propios sobre Odoo, pruebas automáticas, datos de demostración y documentación, como desarrollador independiente, con desarrollo asistido por IA (Claude Code).

## Stack

Odoo Community 19.0 (módulos propios) · Python · JavaScript (OWL) · XML/QWeb · SCSS · PostgreSQL · Módulos de la comunidad OCA · Scripts bash · Claude Code

## Derechos

© 2026 Ivan Fabricio Pedraza Araujo. **Todos los derechos reservados.** Este repositorio es un caso de estudio documental: no contiene código fuente, credenciales ni datos del cliente.
