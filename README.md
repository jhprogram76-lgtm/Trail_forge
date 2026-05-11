# 🚵 TrailForge · MTB Route Planner

> **Plataforma profesional de planificación de rutas para bicicleta de montaña.**  
> Diseñada para centros excursionistas, guías de montaña y ciclistas avanzados.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-4a7c59?style=flat)
![Status](https://img.shields.io/badge/Status-Active-7ec850?style=flat)

---

## 📸 Preview

> Interfaz con escena montañosa nocturna, perfiles de altitud en canvas y sistema de exportación de rutas.

---

## ✨ Características

### 🗺️ Catálogo de Rutas
- 6 rutas predefinidas de zonas reales (Sierra de Guadarrama, Pirineos, Asturias, Teide…)
- Tarjetas con perfil de elevación animado, dificultad, km, tiempo y calorías
- Modal de detalle con gráfico de altitud completo

### ⚙️ Planificador Interactivo
- Introduce distancia, desnivel y altitudes mínima/máxima
- Genera automáticamente el **perfil de elevación** dibujado en `<canvas>`
- Calcula métricas en tiempo real: tiempo estimado, calorías, pendiente media, velocidad

### ⬇️ Exportación de Rutas
| Formato | Uso |
|---------|-----|
| **GPX** | Dispositivos GPS Garmin, Wahoo, etc. |
| **KML** | Google Earth / Google Maps |
| **CSV** | Excel, análisis de datos |
| **HTML** | Ficha imprimible para el centro |

### 🔐 Autenticación
- Sistema de Login y Registro integrado
- Gestión de sesión visual con avatar en la barra de navegación
- Sin dependencias externas — todo vanilla JS

### 🎨 Diseño
- Escena montañosa nocturna generada 100% en **SVG puro** (sin imágenes)
- Paleta forestal: verde pino, lima neón, piedra y nieve
- Tipografía: **Bebas Neue** (display) + **Outfit** (cuerpo) + **Space Mono** (datos)
- Animación de contadores, efectos hover, backdrop blur
- Totalmente **responsive** (móvil, tablet, escritorio)

---

## 🚀 Instalación y Uso

Este proyecto es un **único archivo HTML** — sin dependencias, sin npm, sin build tools.

### Opción 1 — Abrir directamente
```bash
# Clona el repositorio
git clone https://github.com/tu-usuario/trailforge-mtb.git

# Abre el archivo en el navegador
open mtb-routes.html
# o doble clic en el archivo
```

### Opción 2 — GitHub Pages (recomendado)
```bash
# 1. Renombra el archivo
mv mtb-routes.html index.html

# 2. Sube al repositorio
git add index.html
git commit -m "feat: TrailForge MTB Planner"
git push origin main

# 3. Activa GitHub Pages
# Settings → Pages → Deploy from branch → main → / (root)
```
Tu sitio estará disponible en: `https://tu-usuario.github.io/trailforge-mtb`

### Opción 3 — Servidor local
```bash
# Con Python
python3 -m http.server 8000

# Con Node.js
npx serve .
```

---

## 📁 Estructura del Proyecto

```
trailforge-mtb/
│
├── index.html          # Aplicación completa (HTML + CSS + JS)
└── README.md           # Este archivo
```

> Todo el código está contenido en un solo archivo autocontenido por diseño,
> lo que facilita el despliegue y la portabilidad.

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Propósito |
|-----------|-----------|
| **HTML5** | Estructura semántica, Canvas API, SVG |
| **CSS3** | Variables, Grid, Flexbox, Backdrop Blur, Animaciones |
| **JavaScript ES6+** | Lógica de negocio, Canvas 2D, Blob/FileDownload API |
| **Google Fonts** | Bebas Neue, Outfit, Space Mono |
| **Canvas 2D API** | Renderizado de perfiles de elevación |
| **Blob API** | Generación y descarga de archivos GPX/KML/CSV |

---

## 📐 Funcionalidades Técnicas Destacadas

- **Generación de perfil de altitud** con Canvas 2D API — sin librerías de gráficos
- **Exportación GPX/KML** con coordenadas geográficas calculadas dinámicamente
- **SVG procedural** para miniaturas de rutas y escena de fondo
- **IntersectionObserver** para activar animaciones al hacer scroll
- **CSS Custom Properties** para theming consistente

---

## 🏔️ Rutas Incluidas

| Ruta | Zona | Km | Desnivel | Dificultad |
|------|------|----|----------|------------|
| Cima del Águila | Sierra de Guadarrama | 38.5 | 1.420m | 🟠 Difícil |
| Vuelta al Collado | Parque Natural Peñalara | 22.3 | 780m | 🟡 Moderada |
| Ruta de los Pinos | Bosque de Valsaín | 14.8 | 340m | 🟢 Fácil |
| Paso del Diablo | Macizo Central Pirenaico | 54.2 | 2.800m | 🔴 Experto |
| Circular del Hayedo | Parque Natural Redes, Asturias | 28.6 | 1.050m | 🟡 Moderada |
| Sendero Volcánico | Parque Natural Teide, Tenerife | 31.0 | 1.600m | 🟠 Difícil |

---

## 🔮 Roadmap

- [ ] Integración con API de Mapbox / Leaflet para mapas reales
- [ ] Backend con Node.js + base de datos de rutas
- [ ] Carga de archivos GPX propios para análisis
- [ ] Integración meteorológica (Open-Meteo API)
- [ ] Modo PWA para uso offline en el campo
- [ ] Sistema de valoraciones y comentarios

---

## 👤 Autor

**Tu Nombre**  
Desarrollador Web · Estudiante de Ciberseguridad

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/tu-perfil)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/tu-usuario)

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT** — libre para uso personal, educativo y comercial.

---

*Construido con HTML, CSS y JavaScript puro · Sin frameworks · Sin dependencias*
