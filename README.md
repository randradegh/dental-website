# Webapp de Sitios para Odontólogos

Plantilla de sitio web profesional para consultorios odontológicos en México, construida con Astro, Tailwind CSS y bloques reutilizables. Diseño moderno inspirado en los mejores sitios médicos profesionales.

## 🚀 Características

- **Diseño moderno y sofisticado**: Interfaz profesional con gradientes, animaciones suaves, efectos visuales y elementos decorativos
- **Bloques reutilizables (Astro Blocks)**: Componentes modulares que se pueden combinar y reordenar fácilmente
- **Diseño mobile-first**: Optimizado para dispositivos móviles con diseño completamente responsive
- **Configuración mediante archivos JSON**: Personaliza todo el contenido sin tocar código
- **Integración con WhatsApp**: Botones de contacto directo con diseño moderno y animaciones
- **Formulario de contacto avanzado**: Con validación, mensajes de confirmación y diseño profesional
- **Animaciones y transiciones**: Efectos hover, transiciones suaves y elementos decorativos animados
- **Sección de información destacada**: Cards informativas con iconos y efectos visuales
- **SEO optimizado**: Meta tags personalizables y estructura semántica
- **Tipografía moderna**: Uso de la fuente Inter para una apariencia profesional

## 📁 Estructura del Proyecto

```
dental/
├── data/                          # Archivos de configuración
│   ├── clinic.json               # Datos del consultorio
│   ├── doctor.json               # Información del doctor
│   ├── services.json             # Servicios ofrecidos
│   ├── testimonials.json         # Testimonios de pacientes
│   ├── info-highlights.json      # Información destacada
│   └── privacy.json              # Aviso de privacidad
├── src/
│   ├── components/
│   │   ├── blocks/               # Bloques reutilizables
│   │   │   ├── HeroDentist.astro          # Hero principal con estadísticas
│   │   │   ├── ServicesGrid.astro         # Grid de servicios con efectos hover
│   │   │   ├── DoctorProfile.astro         # Perfil del doctor con badges
│   │   │   ├── TestimonialsList.astro     # Testimonios con ratings
│   │   │   ├── AppointmentCTA.astro        # CTA con WhatsApp y formulario
│   │   │   ├── ContactInfo.astro           # Información de contacto
│   │   │   ├── MapEmbed.astro              # Mapa de Google Maps
│   │   │   ├── PrivacyNotice.astro        # Aviso de privacidad
│   │   │   └── InfoHighlight.astro        # Sección de información destacada
│   │   └── layout/               # Componentes de layout
│   │       ├── Header.astro      # Navegación con menú responsive
│   │       ├── Footer.astro       # Pie de página
│   │       └── Layout.astro      # Layout base
│   └── pages/                    # Páginas del sitio
│       ├── index.astro           # Página principal
│       ├── servicios.astro      # Lista de servicios
│       ├── doctor.astro          # Perfil del doctor
│       ├── testimonios.astro     # Testimonios completos
│       ├── agenda.astro          # Formulario de cita
│       ├── contacto.astro        # Información de contacto
│       └── privacidad.astro      # Aviso de privacidad
├── public/                        # Archivos estáticos
│   ├── images/                   # Imágenes del sitio
│   │   ├── doctor_01.png         # Foto del doctor para hero
│   │   └── doctor_02.png         # Foto del doctor para perfil
│   └── favicon.svg               # Favicon
├── astro.config.mjs              # Configuración de Astro
├── tailwind.config.mjs           # Configuración de Tailwind CSS
└── package.json                  # Dependencias del proyecto
```

## 🛠️ Instalación

1. **Instala las dependencias:**
```bash
npm install
```

**Nota**: Este proyecto usa Tailwind CSS para el diseño. Las dependencias incluyen:
- `@astrojs/tailwind` - Integración de Tailwind con Astro
- `tailwindcss` - Framework CSS utility-first

2. **Inicia el servidor de desarrollo:**
```bash
npm run dev
```

3. **Abre tu navegador:**
Navega a [http://localhost:4321](http://localhost:4321)

## 📝 Personalización

### Cambiar datos del consultorio

Edita el archivo `data/clinic.json` con la información de tu consultorio:

```json
{
  "name": "Tu Consultorio Dental",
  "location": {
    "address": "Tu dirección completa",
    "city": "Tu ciudad",
    "state": "Tu estado",
    "references": "Referencias de ubicación"
  },
  "contact": {
    "phone": "+525512345678",
    "whatsapp": "+525512345678",
    "email": "contacto@tudominio.com",
    "whatsappMessage": "Mensaje predefinido para WhatsApp"
  },
  "hours": {
    "monday": "9:00 - 18:00",
    ...
  },
  "mapUrl": "URL del embed de Google Maps"
}
```

### Cambiar información del doctor

Edita `data/doctor.json` con los datos del profesional:

```json
{
  "name": "Dr. Alejandro Jiménez Cobos",
  "cedula": "Cédula Profesional: 12345678",
  "specialty": "Odontología General y Estética",
  "photo": "/images/doctor_02.png",
  "bio": "Biografía del doctor...",
  "education": [...],
  "experience": [...]
}
```

### Agregar/modificar servicios

Edita `data/services.json` para personalizar los servicios ofrecidos:

```json
{
  "services": [
    {
      "id": "general",
      "name": "Odontología General",
      "icon": "🦷",
      "description": "Descripción del servicio",
      "details": "Detalles adicionales",
      "indications": "Para quién es ideal"
    }
  ]
}
```

### Agregar testimonios

Edita `data/testimonials.json` con testimonios reales de pacientes:

```json
{
  "testimonials": [
    {
      "name": "María G.",
      "location": "Col. Roma",
      "text": "Testimonio del paciente...",
      "rating": 5
    }
  ]
}
```

### Personalizar información destacada

Edita `data/info-highlights.json` para cambiar los datos importantes:

```json
{
  "highlights": [
    {
      "title": "Título",
      "description": "Descripción",
      "icon": "🦷"
    }
  ]
}
```

## 🖼️ Imágenes

Coloca las siguientes imágenes en `public/images/`:

- **doctor_01.png**: Foto del doctor para la sección hero (recomendado: 1200x800px)
- **doctor_02.png**: Foto del doctor para el perfil (recomendado: 400x500px)

Las imágenes deben estar optimizadas para web. Se recomienda usar formatos modernos como WebP cuando sea posible.

## 🎨 Personalización de Colores

Los colores principales se pueden personalizar en `tailwind.config.mjs`:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        500: '#0ea5e9',  // Color principal
        600: '#0284c7',  // Color hover
        // ... más variantes
      },
    },
  },
}
```

Los colores se aplican automáticamente a todos los componentes usando las clases de Tailwind.

## 📱 Páginas Incluidas

- **Inicio (/)**: 
  - Hero impactante con estadísticas
  - Grid de servicios destacados
  - Sección de información importante
  - Perfil del doctor
  - Testimonios destacados
  - CTA para agendar cita

- **Servicios (/servicios)**: Lista completa de servicios con detalles e indicaciones

- **El Doctor (/doctor)**: Perfil profesional completo con formación y experiencia

- **Testimonios (/testimonios)**: Todos los testimonios de pacientes con ratings

- **Agenda tu cita (/agenda)**: Formulario completo y botón de WhatsApp

- **Contacto (/contacto)**: Información de contacto, horarios y mapa embebido

- **Aviso de Privacidad (/privacidad)**: Texto legal personalizable

## 🎯 Características del Diseño

### Elementos Visuales Modernos

- **Gradientes**: Uso de gradientes sutiles en fondos y textos
- **Animaciones**: Efectos hover, transiciones suaves, elementos flotantes
- **Sombras**: Sombras suaves para dar profundidad
- **Blur effects**: Efectos de desenfoque para elementos decorativos
- **Badges**: Badges informativos con iconos
- **Cards interactivas**: Cards con efectos hover y transformaciones
- **Wave separators**: Separadores con formas de onda SVG

### Responsive Design

- Diseño mobile-first
- Breakpoints optimizados para tablet y desktop
- Menú hamburguesa en móvil
- Grids adaptativos
- Imágenes responsivas

## 🚀 Build para Producción

```bash
npm run build
```

Los archivos estáticos se generarán en la carpeta `dist/`. Este sitio es completamente estático y se puede desplegar en cualquier hosting estático como:

- Vercel
- Netlify
- GitHub Pages
- Cloudflare Pages
- AWS S3 + CloudFront

## 📦 Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Genera el build de producción
- `npm run preview` - Previsualiza el build de producción
- `npm start` - Alias de `npm run dev`

## 🔧 Tecnologías Utilizadas

- **Astro**: Framework para sitios estáticos
- **Tailwind CSS**: Framework CSS utility-first
- **TypeScript**: Tipado estático
- **HTML5 Semántico**: Estructura semántica para SEO

## 📄 Licencia

Este proyecto es una plantilla reutilizable para consultorios dentales. Puedes usarlo y modificarlo libremente para tus proyectos.

## 🤝 Contribuciones

Las mejoras y sugerencias son bienvenidas. Este es un proyecto en constante evolución para ofrecer la mejor experiencia tanto para odontólogos como para pacientes.

---

**Desarrollado con ❤️ para consultorios dentales en México**
