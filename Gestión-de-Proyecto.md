# 🧭 Instalación del Proyecto - Gestión de Proyecto

Este proyecto de Gestión de Proyectos, desarrollado con **React + Vite + TailwindCSS**.
## ⚙️ Requisitos previos

Antes de continuar, asegurarse de tener:

- [Node.js](https://nodejs.org/) v18 o superior  
- [npm](https://www.npmjs.com/) o [yarn](https://yarnpkg.com/)  
- Git instalado  
- Un editor de código (recomendado: [VS Code](https://code.visualstudio.com/))  

## 📦 Instalación paso a paso

1. **Clonar el repositorio**

   ```bash
   git clone https://github.com/edwinenalbornozar-eng/Gestion-de-Proyecto.git
   cd Gestion-de-Proyecto

2. **Instalar dependencias**
   ```bash
   npm install

3. **Ejecutar en entorno local**
   ```bash
   npm run dev

4. **Abrir en el navegador**
- Normalmente aparece de la siguiente forma:
   ```bash
   http://localhost:5173


---

## ⚙️ **Documentación del Proyecto**
```md
# ⚙️ Software y Tecnologías Utilizadas

## 🧠 Frontend

Herramienta
React.js: Biblioteca principal para la construcción de interfaces dinámicas.
Vite: Herramienta de desarrollo y compilación ultrarrápida.
TailwindCSS: Framework CSS basado en utilidades para un diseño ágil y moderno.
Framer Motion: Librería de animaciones suaves y fluidas en React.
React Router DOM: Manejo de rutas y navegación entre páginas.
Recharts: Librería de visualización de datos utilizada para las gráficas del Dashboard.
React Icons: Iconografía del proyecto, ligera y personalizable.

---

## 🖥️ Entorno de desarrollo

Herramienta
VS Code: Editor principal para codificación.
Git + GitHub: Control de versiones y colaboración.
npm: Gestión de dependencias.


---
# 🧩 Estructura del Proyecto

A continuación se detalla la estructura de carpetas del proyecto con su propósito principal.
project-dashboard/
│
├── src/
│ ├── assets/ # Imágenes, íconos o logos
│ ├── components/ # Componentes reutilizables
│ │ ├── layout/ # Layout principal (Sidebar, Navbar, etc.)
│ │ ├── charts/ # Componentes de gráficas (Recharts)
│ │ └── ui/ # Componentes de interfaz (KpiCard, tablas, etc.)
│ │
│ ├── pages/ # Páginas principales
│ │ ├── dashboard/ # Dashboard principal
│ │ ├── proyectos/ # Módulo de proyectos
│ │ ├── tickets/ # Módulo de tickets
│ │ ├── repos/ # Repositorios
│ │ ├── kpis/ # Indicadores (KPIs)
│ │ └── equipo/ # Información del equipo
│ │
│ ├── App.jsx # Estructura raíz del proyecto
│ ├── main.jsx # Punto de entrada con RouterProvider
│ └── index.css # Estilos globales con Tailwind
│
├── tailwind.config.js # Configuración de TailwindCSS
├── vite.config.js # Configuración del entorno Vite
├── package.json # Dependencias y scripts
└── README.md # Documentación general del proyecto


---

## 🧱 Arquitectura general

- Layout principal: `MainLayout.jsx`
  - Incluye Sidebar + Navbar
  - Carga dinámica de rutas con `<Outlet />`
- Rutas principales: definidas en `main.jsx` usando `createBrowserRouter`
- Componentes dinámicos:  
  - `KpiCard` → Métricas visuales  
  - `PieChartComponent` y `BarChartComponent` → gráficas interactivas  
  - `TicketTable` → tabla dinámica de tickets  
- Diseño: modular, limpio y escalable

---

## 🧠 Principios aplicados
- Reutilización de componentes  
- Separación de responsabilidades  
- Uso de Hooks de React  
- Diseño responsive con TailwindCSS  
- Animaciones controladas con Framer Motion
---
# 📘 Cómo la Wiki de GitHub nos ayuda en la documentación

La Wiki de GitHub es una herramienta clave para mantener la documentación viva del proyecto Gestión de Proyecto, asegurando que cualquier miembro del equipo pueda acceder a la información técnica o funcional actualizada.

---

## 💡 Ventajas principales

1. Centralización del conocimiento  
   Toda la información del proyecto (instalación, estructura, dependencias, etc.) se almacena en un solo lugar accesible.

2. Colaboración en tiempo real  
   Cualquier miembro del equipo puede editar o añadir documentación sin necesidad de modificar el código fuente.

3. Historial de cambios  
   Cada modificación queda versionada mediante Git, lo que permite revertir o revisar versiones previas de la documentación.

4. Fácil integración con GitHub  
   La Wiki se vincula directamente al repositorio del proyecto web, facilitando su mantenimiento y acceso desde la interfaz principal.

---

## 🧩 Cómo la utilizamos en este proyecto

- Documentamos los pasos de instalación y despliegue del Proyecto.  
- Registramos las dependencias y librerías empleadas.  
- Explicamos la estructura modular del código fuente.  
- Mantenemos una guía visual sobre componentes y diseño.  

---

> 📄 La Wiki es parte fundamental del ciclo de vida del software: mantiene la coherencia entre código, diseño y documentación.

