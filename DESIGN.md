# Guía de Diseño: Conservatorio de Música Laurencia Contreras (UBB)

## 1. Propósito e Identidad Visual
Sistema web de gestión académica y administrativa para el Conservatorio de Música Laurencia Contreras de la Universidad del Bío-Bío (Concepción). La interfaz prioriza la claridad de lectura en nóminas, expedientes de alumnos, control de cursos y préstamos de instrumentos.

### Diales de Diseño
* **ENERGY:** `3/10` (Institucional, sobrio, enfocado en precisión administrativa y legibilidad prolongada).
* **RHYTHM:** `4/10` (Espaciado estructurado para tablas de datos, formularios modales y fichas académicas).
* **MOTION:** `3/10` (Transiciones funcionales de `150ms` a `250ms` para colapso de menú, modales y notificaciones, respetando `prefers-reduced-motion: reduce`).

---

## 2. Paleta de Colores y Contraste (WCAG 2.1 AA)

| Token CSS | Valor Hex | Uso | Contraste verificado |
| :--- | :--- | :--- | :--- |
| `--color-primary` | `#0f3b75` | Azul institucional UBB para cabeceras, botones primarios y acentos | `10.57:1` sobre `#ffffff` (AAA) |
| `--color-primary-hover` | `#0a2952` | Estado `:hover` y `:active` de acciones primarias | `13.85:1` sobre `#ffffff` (AAA) |
| `--color-accent` | `#1d4ed8` | Enlaces interactivos e indicadores informativos | `6.70:1` sobre `#ffffff` (AA) |
| `--surface-bg` | `#f8fafc` | Fondo general de la aplicación | Base clara |
| `--surface-card` | `#ffffff` | Contenedores de tablas, tarjetas de resumen y modales | Base blanca |
| `--card-border` | `#e2e8f0` | Líneas divisorias de tarjetas y encabezados | Estructural |
| `--text-dark` | `#0f172a` | Títulos principales, valores numéricos y etiquetas de formulario | `17.80:1` sobre `#ffffff` (AAA) |
| `--text-body` | `#334155` | Texto general de celdas y contenido | `10.30:1` sobre `#ffffff` (AAA) |
| `--text-muted` | `#475569` | Subtítulos, encabezados de tabla y metadatos secundarios | `7.58:1` sobre `#ffffff` (AAA) |
| `--text-light` | `#64748b` | Textos de ayuda y estados vacíos | `4.76:1` sobre `#ffffff` (AA) |
| `--sidebar-bg` | `#1e293b` | Fondo del menú de navegación lateral | Base oscura |
| `--sidebar-link` | `#cbd5e1` | Enlaces inactivos del menú lateral | `9.84:1` sobre `#1e293b` (AAA) |
| `--sidebar-accent` | `#38bdf8` | Ícono activo en navegación lateral | `6.92:1` sobre `#1e293b` (AA) |

### Regla para Estados de Advertencia (`bg-warning`)
Cualquier insignia o indicador sobre fondo amarillo (`#ffc107` o `#fef08a`) debe utilizar texto oscuro (`#0f172a` mediante `text-dark`) para garantizar un contraste superior a `10:1`.

### Tema Oscuro (`[data-bs-theme="dark"]`)
El usuario puede alternar entre tema claro y oscuro desde el menú desplegable de su perfil en la barra superior (`Navbar.js`), persistiendo la preferencia en `localStorage`.

| Token CSS | Valor Hex | Uso | Contraste verificado |
| :--- | :--- | :--- | :--- |
| `--surface-bg` | `#0f172a` | Fondo general de la aplicación en modo oscuro | Base oscura |
| `--surface-card` | `#1e293b` | Tarjetas, tablas, modales y menú desplegable | Base tarjeta oscura |
| `--surface-subtle` | `#162032` | Encabezados de tabla, pies de modal y bloques secundarios | Base sutil oscura |
| `--card-border` | `#334155` | Líneas divisorias y bordes de tarjetas | Estructural |
| `--text-dark` | `#f8fafc` | Títulos principales, valores clave y etiquetas | `13.5:1` sobre `#1e293b` (AAA) |
| `--text-body` | `#e2e8f0` | Texto general de celdas y contenido | `11.1:1` sobre `#1e293b` (AAA) |
| `--text-muted` | `#94a3b8` | Metadatos, subtítulos y encabezados de tabla | `5.25:1` sobre `#1e293b` (AA) |
| `--color-accent` | `#60a5fa` | Enlaces, acentos e íconos primarios en modo oscuro | `5.88:1` sobre `#1e293b` (AA) |

---

## 3. Tipografía y Jerarquía
* **Identidad en cabecera (`.main-header-title`):** `"Niconne", cursive` con escala fluida `clamp(1.3rem, 3.5vw, 1.85rem)` para preservar la identidad histórica del Conservatorio sin desbordar en móviles.
* **Cuerpo y controles (`body`):** `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`.
* **Datos tabulares y códigos:** `font-monospace` para RUT y códigos de cursos (`INS-VIOL-N1-261`), y `font-variant-numeric: tabular-nums` en columnas numéricas (notas, porcentajes, años y montos).

---

## 4. Estructura Responsiva y Accesibilidad
* **Escritorio (`>= 768px`):** Barra lateral izquierda colapsable (`220px` expandida, `64px` colapsada) junto al área `<main>` flexible.
* **Móvil (`< 768px`):** La barra lateral se oculta fuera del lienzo y se despliega como cajón superpuesto desde el botón de menú de la cabecera (`44x44px`), liberando el 100% del ancho para el contenido principal.
* **Teclado y Foco:** Todos los controles interactivos utilizan elementos nativos (`<button>`, `<a>`, `<input>`, `<select>`) o declaran `role`, `tabindex="0"` y soporte para `Enter`/`Space`, con anillo `:focus-visible` de alto contraste (`2px solid #0f3b75`).
