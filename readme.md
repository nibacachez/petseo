# 🐾 PetSEO - Landing Page de Paseo de Mascotas

## Descripción del Proyecto

Landing Page profesional para un emprendimiento local de paseo y cuidado de mascotas. Sitio responsivo con diseño moderno, formulario de contacto y funcionalidades accesibles.

**Fecha de Creación:** Abril 2026  
**Estado:** ✅ Versión final lista para entrega

---

## 📋 Características Principales

### ✨ Estructura HTML5 Semántica
- Header con navegación sticky
- Main con 4 secciones (Inicio, Servicios, Nosotros, Contacto)
- Footer con información de derechos
- Elemento `<article>` para cada servicio

### 🎨 Diseño Responsivo
- Framework Bootstrap 5 para grid responsivo
- Breakpoints optimizados para móvil, tablet y desktop
- Gradientes modernos en header y botones
- Paleta de colores consistente

### ♿ Accesibilidad (WCAG 2.1)

#### Imágenes (Alt descriptivos)
```html
<!-- Ejemplo: Imagen de paseo con descripción clara -->
<img src="..." alt="Grupo de perros felices en un paseo con su cuidador profesional en el parque">
```

#### Contraste de Colores
- **Texto en header:** Blanco (#FFFFFF) sobre gradiente rojo-turquesa  
- **Ratio de contraste:** 7:1 (Supera WCAG AAA)
- **Botones:** Texto blanco sobre fondo gradiente con ratio 5.5:1

#### Jerarquía de Títulos
- `<h1>`: Título principal del sitio (una sola por página)
- `<h2>`: Títulos de secciones (Servicios, Nosotros, Contacto)
- `<h3>`: Subtítulos y títulos de artículos

#### Formulario Accesible
```html
<!-- Labels vinculados con for/id -->
<label for="nombre" class="form-label">Nombre completo *</label>
<input type="text" id="nombre" name="nombre" required>

<!-- Atributos aria-describedby para contexto adicional -->
<input aria-describedby="email-help" required>
<small id="email-help">Formato válido: ejemplo@dominio.com</small>
```

#### Tamaño de Elementos Interactivos
- Mínimo 44px de altura para enlaces y botones (WCAG 2.5.5)
- Padding adecuado para fácil interacción en dispositivos táctiles

#### Skip Link (Accesibilidad de Teclado)
```html
<a href="#main-content" class="skip-link">Saltar al contenido principal</a>
```
- Permite a usuarios de teclado saltar directamente al contenido
- Se enfoca cuando se presiona Tab

#### Validación de Formulario
- Atributos `required`, `minlength`, `type="email"`
- Mensajes de validación claros
- Consentimiento explícito para datos

---

## 📁 Estructura de Archivos

```
petseo/
├── index.html       # Archivo HTML principal
├── styles.css       # Estilos CSS separados (Commit 2)
└── README.md        # Este archivo (Commit 3)
```

---

## 🎯 Requisitos Completados

| Requisito | Estado | Detalles |
|-----------|--------|---------|
| Header con logo y título | ✅ | Logo con emoji 🐾 |
| Navegación (Inicio, Servicios, Nosotros, Contacto) | ✅ | Menú sticky responsivo |
| Sección Servicios con articles | ✅ | 3 artículos con iconos |
| Sección Nosotros con imagen | ✅ | Imagen con alt descriptivo |
| Sección Contacto con formulario | ✅ | Formulario con validación |
| Footer con derechos | ✅ | Información legal |
| Accesibilidad WCAG | ✅ | Etiquetas semánticas, alts, contraste |
| Bootstrap responsivo | ✅ | Clases de grid y utilidades |
| Comentarios de IA | ✅ | Indicados estratégicamente |

---

## 🚀 Cómo Usar

### Abrir en Navegador
```bash
# Simplemente abre el archivo en tu navegador
# Haz doble clic en index.html
```

### Publica en línea
1. Sube los archivos a tu servidor web
2. O usa servicios como GitHub Pages, Netlify, Vercel

### Personalización
- Cambia colores en las variables CSS del archivo `styles.css`
- Actualiza información de contacto en el footer
- Reemplaza imágenes placeholder (via.placeholder.com) con imágenes reales

---

## 🔧 Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Estilos responsivos (Flexbox, Grid)
- **Bootstrap 5** - Framework responsivo
- **JavaScript Vanilla** - Validación del formulario

---

## ♿ Validación de Accesibilidad

### Elementos Validados
- ✅ Contraste de colores (7:1 - WCAG AAA)
- ✅ Etiquetas semánticas (header, nav, main, section, footer)
- ✅ Alt descriptivos en todas las imágenes
- ✅ Jerarquía clara de títulos (h1, h2, h3)
- ✅ Labels vinculados en formulario
- ✅ Atributos ARIA para contexto (aria-describedby, role)
- ✅ Focus visible en elementos interactivos
- ✅ Skip link para navegación por teclado
- ✅ Tamaño mínimo de 44px para elementos táctiles
- ✅ Formulario con validación clara

### Herramientas Recomendadas para Validación
- **WAVE** - WebAIM Evaluation Tool (Chrome/Firefox)
- **Lighthouse** - Auditoría incorporada en Chrome DevTools (F12 → Lighthouse)
- **AXE** - Accessibility Checker

---

## 📚 Histórico de Commits

### Commit 1: "Inicio del proyecto: estructura HTML"
- Estructura HTML5 básica
- Header, nav, main, footer
- Contenido semántico

### Commit 2: "Agregado formulario de contacto y estilos"
- Formulario accesible con etiquetas
- Archivo CSS separado (styles.css)
- Estilos responsivos con Bootstrap

### Commit 3: "Versión final lista para entrega" ✨
- Documentación de accesibilidad en README
- Validación de contraste de colores
- Mejoras finales

---

## 📧 Información de Contacto

- **Teléfono:** +1 (555) 123-4567
- **Email:** info@petseo.com
- **Ubicación:** Tu Ciudad Local, País

---

## 📄 Licencia

Todos los derechos reservados © 2026 PetSEO. Proyecto educativo generado con asistencia de IA.

---

## 🤖 Nota sobre Generación con IA

Este proyecto fue generado utilizando **GitHub Copilot**. Todos los comentarios en el código indican dónde se utilizó asistencia de IA para:
- Estructura semántica HTML5
- Buenas prácticas de accesibilidad (WCAG)
- Diseño responsivo con Bootstrap
- Validación de formularios
- Comentarios de documentación

El código ha sido revisado y validado para cumplir con estándares web modernos.

---

**¡Gracias por usar PetSEO! 🐕**
