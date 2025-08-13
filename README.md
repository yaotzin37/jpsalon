# jpsalon
# Plan de Implementación para José Plascencia Salon

## Estructura de Proyecto Final

```plaintext
jose-plascencia-salon/
├── assets/
│   ├── css/
│   │   ├── main.css
│   │   └── tailwind.css
│   ├── js/
│   │   └── main.js
│   └── img/
│       ├── hero/
│       │   └── hero-bg.webp
│       ├── services/
│       │   ├── barberia.webp
│       │   ├── corte-dama.webp
│       │   ├── colorimetria.webp
│       │   ├── maquillaje.webp
│       │   ├── tratamientos.webp
│       │   └── manicura.webp
│       ├── gallery/
│       │   ├── gallery-01.webp
│       │   ├── gallery-02.webp
│       │   ├── ...
│       │   └── gallery-06.webp
│       └── social/
│           └── og-image.jpg
├── index.html
├── tailwind.config.js
├── package.json
├── postcss.config.js
└── README.md
```

## Instrucciones de Implementación

### 1. Configuración Inicial
```bash
# Crear estructura de directorios
mkdir -p jose-plascencia-salon/assets/{css,js,img/{hero,services,gallery,social}}
cd jose-plascencia-salon

# Inicializar proyecto npm
npm init -y

# Instalar dependencias
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 2. Configurar Tailwind CSS
**tailwind.config.js**
```javascript
module.exports = {
  content: ["./index.html"],
  theme: {
    extend: {
      colors: {
        primary: '#DA7D0B',
        secondary: '#629659',
        light: '#F3F8F1',
        accent: '#94AAAC'
      },
      fontFamily: {
        'playfair': ['Playfair Display', 'serif'],
        'raleway': ['Raleway', 'sans-serif']
      }
    },
  },
  plugins: [],
}
```

**postcss.config.js**
```javascript
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  }
}
```

### 3. Configurar CSS
**src/input.css**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom styles */
@layer components {
  .nav-link {
    @apply relative;
  }
  .nav-link::after {
    @apply content-[''] absolute w-0 h-0.5 bottom-0 left-0 bg-primary transition-all duration-300;
  }
  .nav-link:hover::after {
    @apply w-full;
  }
}
```

### 4. Procesar CSS
```bash
npx tailwindcss -i ./src/input.css -o ./assets/css/tailwind.css --watch
```

### 5. Implementar HTML Base
**index.html** (estructura básica)
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>José Plascencia Salon | Estilo y Elegancia</title>
  <link rel="stylesheet" href="./assets/css/tailwind.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Raleway:wght@300;400;600&display=swap" rel="stylesheet">
</head>
<body class="bg-light text-gray-800">
  <!-- Contenido será generado por el agente -->
  <script src="./assets/js/main.js"></script>
</body>
</html>
```

### 6. Optimización de Imágenes
Ejecutar este script para procesar imágenes (requiere ImageMagick y cwebp):

**optimize-images.sh**
```bash
#!/bin/bash

# Convertir imágenes a WebP y redimensionar
convert_image() {
  input=$1
  output=$2
  width=$3
  quality=$4
  
  magick "$input" -resize ${width}x -quality $quality -strip "$output"
  cwebp -q $quality "$output" -o "${output%.*}.webp"
  rm "$output"  # Eliminar versión JPEG temporal
}

# Procesar imágenes hero
convert_image "source/hero-bg.jpg" "assets/img/hero/hero-bg-temp.jpg" 1920 85

# Procesar imágenes de servicios
services=("barberia" "corte-dama" "colorimetria" "maquillaje" "tratamientos" "manicura")
for service in "${services[@]}"; do
  convert_image "source/services/${service}.jpg" "assets/img/services/${service}-temp.jpg" 800 90
done

# Procesar galería
for i in {1..6}; do
  convert_image "source/gallery/gallery-${i}.jpg" "assets/img/gallery/gallery-$(printf '%02d' $i)-temp.jpg" 1200 90
done
```

### 7. Implementar Funcionalidad JavaScript
**assets/js/main.js**
```javascript
// Mobile menu toggle
document.getElementById('mobileMenuButton')?.addEventListener('click', () => {
  document.getElementById('mobileMenu').classList.toggle('hidden');
});

// Language toggle functionality
document.getElementById('languageToggle')?.addEventListener('click', () => {
  document.querySelectorAll('.es-text, .en-text').forEach(el => {
    el.classList.toggle('hidden');
  });
});

// Smooth scrolling
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', function(e) {
    e.preventDefault();
    const target = document.querySelector(this.getAttribute('href'));
    if (target) {
      target.scrollIntoView({ behavior: 'smooth' });
    }
  });
});

// Form submission
document.querySelector('form')?.addEventListener('submit', function(e) {
  e.preventDefault();
  // Aquí iría la integración con API de reservas
  alert('Gracias por tu mensaje! Te contactaremos pronto.');
  this.reset();
});

// Animations on scroll
function initAnimations() {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-fadeInUp');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.service-card, .gallery-item').forEach(el => {
    el.classList.add('opacity-0', 'translate-y-8', 'transition-all', 'duration-500');
    observer.observe(el);
  });
}

window.addEventListener('DOMContentLoaded', initAnimations);
```

### 8. SEO y Metadatos Esenciales
```html
<head>
  <!-- ... -->
  <meta name="description" content="Salón de belleza profesional en La Peñita de Jaltemba, Nayarit. Servicios de barbería, cortes de cabello, colorimetría y tratamientos capilares.">
  <meta name="keywords" content="peluquería, barbería, belleza, La Peñita de Jaltemba, tratamientos capilares">
  <meta name="author" content="José Plascencia Salon">
  
  <!-- Open Graph -->
  <meta property="og:title" content="José Plascencia Salon | Estilo y Elegancia">
  <meta property="og:description" content="Cuidado, estilo, elegancia y confianza para él y para ella">
  <meta property="og:image" content="https://tudominio.com/assets/img/social/og-image.jpg">
  <meta property="og:url" content="https://tudominio.com">
  <meta property="og:type" content="website">
  
  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image">
  
  <!-- Schema.org -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "BeautySalon",
    "name": "José Plascencia Salon",
    "image": "https://tudominio.com/assets/img/logo.png",
    "telephone": "+52-333-397-8443",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Bahía de ballenas #1 Bis",
      "addressLocality": "La Peñita de Jaltemba",
      "addressRegion": "Nayarit",
      "postalCode": "63720",
      "addressCountry": "MX"
    },
    "openingHoursSpecification": [
      {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": ["Monday", "Tuesday", "Thursday", "Friday"],
        "opens": "10:00",
        "closes": "14:00"
      },
      {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": ["Monday", "Tuesday", "Thursday", "Friday"],
        "opens": "16:00",
        "closes": "21:00"
      },
      {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": "Saturday",
        "opens": "10:00",
        "closes": "21:00"
      },
      {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": "Sunday",
        "opens": "15:00",
        "closes": "21:00"
      }
    ],
    "priceRange": "$$"
  }
  </script>
</head>
```

### 9. Configuración de Producción
```bash
# Optimizar CSS para producción
NODE_ENV=production npx tailwindcss -i ./src/input.css -o ./assets/css/tailwind.css --minify

# Optimizar imágenes (ejecutar script optimize-images.sh)
./optimize-images.sh

# Comprimir recursos
npm install -g clean-css-cli terser
cleancss -o assets/css/tailwind.min.css assets/css/tailwind.css
terser assets/js/main.js -o assets/js/main.min.js -c -m
```

### 10. Despliegue
Configurar en hosting con:
- Compresión Gzip/Brotli habilitada
- Cache Headers para assets estáticos (1 año)
- SSL/TLS obligatorio
- Redirección www a dominio raíz

## Checklist Final

- [ ] Todas las secciones HTML implementadas
- [ ] Estilos Tailwind completamente configurados
- [ ] Imágenes optimizadas en formato WebP
- [ ] Funcionalidad JavaScript probada
- [ ] Metadatos SEO completos
- [ ] Schema.org implementado
- [ ] Versión móvil responsive
- [ ] Pruebas en Lighthouse > 90
- [ ] Formulario de contacto funcional
- [ ] Internacionalización ES/EN operativa
- [ ] Archivos minificados para producción

## Recursos Adicionales

1. **Documentación Tailwind CSS:**  
   https://tailwindcss.com/docs

2. **Optimizador de Imágenes:**  
   https://squoosh.app/

3. **Validador Schema.org:**  
   https://validator.schema.org/

4. **Generador de Open Graph:**  
   https://ogp.me/

5. **Pruebas de Rendimiento:**  
   https://pagespeed.web.dev/

Este plan proporciona todas las instrucciones necesarias para que un agente cree el proyecto completo de manera eficiente y profesional.
