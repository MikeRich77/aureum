<div align="center">

<img src="assets/icon.svg" width="96" alt="Logo de AUREUM" />

# AUREUM

**Finanzas personales con estilo de tarjeta de lujo.**
Gastos, ingresos, presupuestos y patrimonio (cripto, acciones y cuentas) en una sola app para iPhone.

[**Probar la app en vivo →**](https://gastos-silk-nu.vercel.app)

`React 19` · `TypeScript` · `Vite` · `Supabase` · `PWA` · `Motion` · `Playwright`

</div>

---

> 🔒 **El código fuente es privado.** Este repositorio es el escaparate del proyecto: qué hace, cómo está construido y cómo se ve.
> *Source code is private. This repo is a showcase of the product, its architecture and its design.*

## Capturas

<p align="center">
  <img src="screenshots/01-inicio.png" width="240" alt="Inicio con la tarjeta de balance" />
  <img src="screenshots/02-tarjeta-reverso.png" width="240" alt="Reverso de la tarjeta 3D" />
  <img src="screenshots/03-patrimonio.png" width="240" alt="Patrimonio con gráfico" />
</p>
<p align="center">
  <img src="screenshots/04-movimientos.png" width="240" alt="Lista de movimientos" />
  <img src="screenshots/05-analisis.png" width="240" alt="Análisis del mes" />
  <img src="screenshots/07-disenos-tarjeta.png" width="240" alt="Galería de diseños de tarjeta" />
</p>

<sub>Capturas hechas con datos de ejemplo inventados.</sub>

## Qué hace

- **Tarjeta de balance 3D.** Se inclina con el dedo y gira para enseñar ingresos, gastos y ahorro. Tiene 17 diseños (Flow, Black Card, Platino, Carbono, Billete de oro…) o una foto tuya recortada a medida.
- **Registrar en 3 toques.** Nombre, importe y categoría, con un teclado numérico propio. También desde un **Atajo de iPhone** o tocando dos veces la parte trasera del móvil.
- **Análisis del mes.** Comparación con el mes anterior al mismo día, presupuestos por categoría, gastos recurrentes, objetivos de ahorro y un resumen automático al cerrar el mes.
- **Patrimonio.** Cripto, acciones y cuentas digitales con gráfico de evolución (1S / 1M / 3M / Máx), reparto por tipo y precios actualizados.
- **Personal y Empresa.** Ámbitos separados y varias tarjetas, en euros, dólares o pesos.
- **Privacidad.** Bloqueo con Face ID / huella, ocultar importes con un toque y datos solo visibles para su dueño.

## Cómo está construida

```
 iPhone (PWA instalada)
 ┌──────────────────────────────────────────┐
 │  React 19 + TypeScript                   │
 │  ├─ Pantallas: Inicio, Movimientos,      │
 │  │   Análisis, Ajustes                   │
 │  ├─ UI propia: tarjeta 3D, gráficos SVG, │
 │  │   teclado, hojas deslizables          │
 │  └─ Estado local-first ─► IndexedDB      │  ← funciona sin conexión
 │        │                                 │
 │   Service Worker (caché + auto-update)   │
 └────────┼─────────────────────────────────┘
          │ sincronización en segundo plano
          ▼
   Supabase (Auth + Postgres con RLS)       ← cada usuario solo ve lo suyo
          ▲
          │
   Funciones serverless en Vercel
   ├─ /api/anadir   → puente para el Atajo de iPhone
   └─ /api/precios  → precios de cripto y acciones
```

**Decisiones técnicas destacadas**

| Decisión | Por qué |
| --- | --- |
| **Local-first** (IndexedDB y después la nube) | La app abre al instante y funciona sin cobertura; la nube solo sincroniza. |
| **PWA en vez de App Store** | Se instala desde Safari, se actualiza sola y no hay que pasar revisión de Apple. |
| **Sin librerías de gráficos** | Gráficos SVG hechos a mano: más ligeros y con el estilo exacto de la marca. |
| **Efecto cristal sin `backdrop-filter`** | En iPhone provocaba parpadeos; se recreó con degradados fijos y capas translúcidas. |
| **Animaciones con física** (`motion`, springs) | La tarjeta responde al dedo con inercia real en vez de moverse de golpe. |
| **Seguridad de fila (RLS) en Postgres** | La base de datos impide por sí misma que un usuario lea datos de otro. |

## Calidad

- **Pruebas end-to-end con Playwright**: más de 30 comprobaciones automáticas en tamaño iPhone (flujos de registro, tarjeta, diseños, moneda, borrado, sincronización).
- TypeScript estricto y build de producción sin errores antes de cada publicación.
- Unas 7.000 líneas de TypeScript/React escritas desde cero.

## Cronología

- **Nov 2026**: primera versión: registro de gastos y sincronización.
- **Dic 2026**: Atajo de iPhone, análisis, presupuestos, patrimonio y bloqueo biométrico.
- **Ene 2027**: rediseño completo: tarjeta 3D, modo cristal, 17 diseños y nuevo logo.
- **Próximo**: actualización mensual el primer domingo de cada mes y prueba con usuarios reales.

## Licencia

© 2026-2027 MikeRich77. Todos los derechos reservados. El código, el diseño y las capturas no pueden reutilizarse sin permiso.

---

<div align="center">
<sub>Diseñada y desarrollada por <a href="https://github.com/MikeRich77">MikeRich77</a>, construida con ayuda de IA (Claude Code).</sub>
</div>
