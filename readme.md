# 💰 SmartBudget

**SmartBudget** es una aplicación web de finanzas personales diseñada para ayudar a los usuarios a gestionar sus ingresos, gastos y presupuestos mensuales de forma intuitiva y eficiente.

---

## 🚀 Características Principales

*   **Arquitectura SASS Profesional:** Estructurada bajo el patrón modular 7-1.
*   **Metodología BEM:** Código CSS limpio, escalable y fácil de mantener.
*   **Diseño Responsive:** Totalmente adaptado a dispositivos móviles gracias a Bootstrap 5.
*   **Interfaz Moderna:** Ventanas modales dinámicas y colapsos fluidos para navegación móvil.

---

## 🛠️ Tecnologías Utilizadas

*   [HTML5](https://mozilla.org) - Estructura semántica de la aplicación.
*   [Bootstrap 5](https://getbootstrap.com) - Framework de estilos y componentes responsivos.
*   [SASS / SCSS](https://sass-lang.com) - Preprocesador para modularización de estilos avanzados (Patrón 7-1).
*   [BEM](https://wikipedia.org) - Metodología de nomenclatura para los selectores CSS.

---

## 📦 Estructura del Proyecto SASS (Patrón 7-1)

El diseño de estilos sigue la arquitectura recomendada por la comunidad:
```text
sass/
│
├── abstracts/      # Variables, funciones y mixins de Bootstrap/propios
├── base/           # Tipografías, estilos globales y resets
├── components/     # Botones, tarjetas, ventanas modales
├── layout/         # Navegación (Navbar), Footer, Grid del formulario
├── pages/          # Estilos específicos de la página de inicio
└── main.scss       # Archivo centralizador que importa los módulos
```

---

## 💻 Instalación y Uso Local

Si deseas ejecutar este proyecto localmente, sigue estos pasos:

1. Clona el repositorio:
   ```bash
   git clone https://github.com/ninoskacp/SmartBudget
   ```
2. Abre el proyecto en tu editor de código (ej. VS Code).
3. Asegúrate de compilar el archivo SASS ejecutando la extensión Live Sass Compiler ("Watch Sass").
4. Abre el archivo `index.html` con la extensión Live Server.

---

## 👤 Autor

*   **Ninoska Castro Perez** - *Desarrollador Front-end* - [ninoskacp](https://github.com)
*
---

## 📐 Justificación Metodológica y de Diseño

Para el desarrollo de **SmartBudget** se aplicaron las mejores prácticas de la industria con el fin de garantizar un producto escalable y de alto rendimiento:

*   **Patrón Arquitectónico SASS (7-1):** Se estructuró el proyecto dividiendo los estilos en carpetas específicas (`abstracts`, `base`, `components`, `layout`, `pages`). Esto evita el código espagueti, facilita la localización de errores y permite modularizar los archivos de estilos de manera profesional.
*   **Metodología BEM (Block-Element-Modifier):** Se utilizó para nombrar las clases de CSS (ej. `.card`, `.card__button`, `.card__button--success`). Esto elimina los problemas de especificidad, asegura que los estilos no se rompan entre componentes y hace que el código sea autodocumentado y fácil de leer para otros desarrolladores.
*   **Framework Bootstrap 5:** Se seleccionó para acelerar el desarrollo del diseño adaptativo a través de su sistema de grilla fluida (`Grid System`) y utilidades de espaciado. Esto garantiza una experiencia de usuario consistente, óptima y accesible.
*