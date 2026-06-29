# FlowFin — Frontend

## Propósito

Este repositorio es la SPA (Single Page Application) de **FlowFin**, un asistente de IA de finanzas personales. Su responsabilidad es permitir al usuario conectar su cuenta de Gmail, visualizar sus transacciones clasificadas por IA y explorar su situación financiera a través de gráficas — tanto predefinidas como generadas dinámicamente por consultas en lenguaje natural.

## Qué hace esta aplicación

FlowFin presenta un dashboard financiero personal construido a partir de datos extraídos de los correos del usuario. El usuario puede ver un resumen siempre visible de ingresos vs gastos, y además consultar conceptos financieros en lenguaje natural para que la IA genere la gráfica más adecuada como respuesta visual.

## Stack

- **Framework**: React 19
- **Build tool**: Vite 8
- **Lenguaje**: TypeScript (modo strict)
- **Linting**: Oxlint
- **Comunicación con backend**: API REST (fetch / cliente HTTP)

## Áreas funcionales

Las siguientes son las áreas de la interfaz que este frontend debe cubrir. La estructura de carpetas y componentes se irá definiendo a medida que se construya cada área:

- **Conexión de cuenta**: Flujo de autorización OAuth2 con Gmail — el usuario conecta su cuenta para que el backend pueda leer sus correos.
- **Dashboard principal**: Vista central con las gráficas predefinidas siempre visibles:
  - **Ingresos vs Gastos**: comparativa del período actual.
- **Consulta financiera con IA**: Interfaz de prompt donde el usuario escribe una consulta sobre un concepto financiero (ej. "¿cómo han evolucionado mis gastos en transporte?"). El backend responde con la especificación de una gráfica que el frontend renderiza dinámicamente. El tipo de gráfica y su contenido no están predefinidos — los determina la IA.
- **Listado de transacciones**: Vista de todas las transacciones detectadas en correos, con filtros básicos (período, categoría, tipo).
- **Insights de IA**: Sección con observaciones y recomendaciones generadas automáticamente a partir de los datos financieros del usuario.

## Convenciones

- Organizar componentes por feature (dominio), no por tipo (components/, pages/, etc.).
- Estado global mínimo — preferir estado local o contexto acotado por feature.
- Toda comunicación con el servidor va al backend de FlowFin via API REST.
- Las gráficas dinámicas se renderizan a partir de la especificación que devuelve el backend; el frontend no decide qué graficar.

## Charts

All charts are built with **shadcn/ui Charts** — a theming wrapper on top of **Recharts**. Never use another chart library.

### Installed packages

`recharts`, `tailwindcss` + `@tailwindcss/vite`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`

### Key files

- `src/components/ui/chart.tsx` — exports `ChartContainer`, `ChartTooltip`, `ChartTooltipContent`, `ChartLegend`, `ChartLegendContent`
- `src/lib/utils.ts` — exports `cn()` (clsx + tailwind-merge)
- `src/index.css` — defines `--color-chart-1` through `--color-chart-5` for light and dark mode under `@theme`
- `components.json` — shadcn config; run `npx shadcn@latest add <component>` to add more UI components

### Predefined charts (built at design time, always on the dashboard)

- **Income chart** — income over time
- **Expenses chart** — expenses over time

### Dynamic charts (AI-generated at runtime)

When the user submits a financial concept prompt, the backend calls the AI and returns a chart specification. The frontend receives that spec and renders it using the available Recharts primitives. The frontend never decides what to chart — it only renders what the backend describes.

### Implementation pattern

Wrap any Recharts chart type inside `<ChartContainer config={...}>`. Use `ChartTooltip` and `ChartLegend` from `@/components/ui/chart`. Reference colors via `var(--color-chart-N)` (1–5).

Available Recharts chart types: `BarChart`, `AreaChart`, `LineChart`, `PieChart`, `RadarChart`.
