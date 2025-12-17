# Prueba Técnica - Front End AIEP
## Intranet - Mis Solicitudes

Proyecto desarrollado como parte de la prueba técnica para el cargo de Coordinador/a de experiencia digital en AIEP.

---

## 📋 Descripción

Este proyecto implementa dos vistas principales de la intranet de AIEP:

1. **Vista de Login (Iniciar sesión)**: Página de autenticación con panel de bienvenida y formulario de ingreso.
2. **Vista Mis Solicitudes**: Panel principal donde los usuarios pueden visualizar, filtrar y gestionar sus solicitudes.

---

## 🗂️ Estructura del Proyecto

```
desafio-aiep/
├── html/
│   ├── login.html              # Vista 1: Página de inicio de sesión
│   └── mis-solicitudes.html    # Vista 2: Dashboard de solicitudes
├── css/
│   ├── styles.css              # Estilos globales y variables CSS
│   ├── login.css               # Estilos específicos para login
│   └── dashboard.css           # Estilos específicos para dashboard
├── assets/                     # Recursos Graficos 
└── README.md                   # Documentación del proyecto
```

---

## 🎨 Decisiones de Diseño

### Colores
Se implementó una paleta de colores fiel al diseño de Figma, utilizando variables CSS para facilitar el mantenimiento:

- **Colores institucionales**: Azules navy (#002548, #024588, #102A8A)
- **Colores de acción**: Azul primario (#0065DC), Rojo (#B40000)
- **Estados de solicitudes**:
  - Ingresada: Verde (#DFF5DE)
  - En espera del colaborador: Morado (#F3E3F8)
  - Cancelada: Rojo (#FFEAEA)
  - En espera del estudiante: Gris claro (#F0F1F2)
  - Cerrada: Gris (#CCCED1)

### Tipografías
- **Ubuntu**: Para títulos y elementos destacados (Bold, Medium, Regular)
- **Verdana**: Para textos del cuerpo y formularios
- Fuente Ubuntu cargada desde Google Fonts para mayor compatibilidad

---

## 🔧 Tecnologías Utilizadas

- **HTML5 semántico**: Uso de etiquetas apropiadas (`<header>`, `<main>`, `<footer>`, `<article>`, `<nav>`, etc.)
- **CSS3**: Con variables personalizadas, Flexbox y Grid
- **JavaScript vanilla**: Solo para funcionalidad de mostrar/ocultar contraseña
- Sin frameworks externos (cumple con requisitos de la prueba)

---

## ✨ Características Implementadas

### Vista de Login
- **Layout de dos columnas**: Panel de bienvenida y formulario
- **Formulario accesible**: Con labels apropiados y atributos ARIA
- **Toggle de contraseña**: Funcionalidad JavaScript para mostrar/ocultar
- **Estados hover y focus**: Feedback visual en todos los elementos interactivos
- **Responsive**: Se adapta a  móviles con diseño en columna

### Vista Mis Solicitudes
- **Header sticky**: Se mantiene visible al hacer scroll
- **Menú de usuario**: Con dropdown al hacer hover
- **Temporizador de sesión**: Indicador visual del tiempo restante
- **Sistema de filtros**: Dropdowns, selector de rango y búsqueda
- **Grid responsivo**: Tarjetas que se adaptan al tamaño de pantalla
- **Estados visuales**: Badges de colores según el estado de la solicitud
- **Footer completo**: Con navegación y redes sociales

---

## 📱 Responsive Design

El diseño es completamente responsive con tres breakpoints principales:

- **Desktop**: > 968px (layout completo)
- **Móvil**: ≤ 640px (layout en una sola columna, elementos simplificados)


---

## 🚀 Cómo Visualizar

1. Extraer el archivo ZIP en una carpeta local
2. Abrir los archivos HTML en un navegador:
   - `html/login.html` - Vista de inicio de sesión
   - `html/mis-solicitudes.html` - Vista del dashboard

**Nota**: Los archivos están vinculados correctamente con rutas relativas, por lo que funcionarán al abrir directamente desde el sistema de archivos.

---


## 👤 Autor

Desarrollado como parte de la prueba técnica para AIEP.

---

## 📄 Licencia

Este proyecto fue creado exclusivamente para fines de evaluación técnica.
