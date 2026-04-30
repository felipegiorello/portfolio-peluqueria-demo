# Proyecto: Negocio de desarrollo web para comercios y pymes

## Contexto del negocio
Desarrollador independiente construyendo webs para comercios locales
y pymes en Argentina. Foco en calidad media a precio justo, volumen
sobre clientes premium. Disponibilidad: 5–15 horas semanales.

---

## Stack obligatorio
- Frontend: HTML + CSS + JavaScript puro
- Sin frameworks (React, Vue, etc.) salvo que sea estrictamente necesario
  y esté explícitamente solicitado
- Deploy: Netlify (plan gratuito)
- Versionado: Git + GitHub (un repo por proyecto)
- Backend: .NET/C# solo si el proyecto lo requiere. Hosteado en Railway
  o Render plan gratuito

## Integraciones permitidas (prioridad costo cero)
- WhatsApp: botón con mensaje pre-cargado o Callmebot API
- Formulario de contacto: Formspree o Web3Forms
- Catálogo dinámico: Google Sheets API
- Turnos/reservas: Calendly embed (plan gratuito) o Google Calendar API
- Dashboard: Looker Studio + Google Sheets embebido
- NO usar integraciones con costo mensual sin consultar antes

---

## Estructura de cada proyecto

```
proyecto/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   ├── images/
│   └── fonts/
└── README.md
```

---

## Convenciones de código

### HTML
- Semántico: usar section, article, nav, header, footer, main correctamente
- Comentarios de sección: , , 
- Sin inline styles salvo excepciones muy puntuales

### CSS
- Variables CSS para colores y tipografías en :root
- Nomenclatura BEM: .bloque__elemento--modificador
- Mobile-first: base mobile, media queries para desktop
- Un archivo por proyecto (styles.css), sin splits salvo que supere ~600 líneas
- Paleta y fuentes definidas en :root al inicio del archivo

### JavaScript
- Vanilla JS, sin jQuery ni lodash
- Event listeners declarados al final del archivo
- Comentarios en español
- Sin console.log en producción

---

## Módulos opcionales disponibles
Cuando el cliente los solicite, agregar como archivos separados:
- whatsapp.js / whatsapp-section en HTML
- contact-form.js (Formspree o Web3Forms)
- catalog.js (Google Sheets API)
- booking-section (embed Calendly)
- No crear módulos no solicitados

---

## Demos del portfolio
Cinco demos de rubros ficticios en construcción:
- demo-restaurante → estilo moderno, oscuro, tipografía serif
- demo-peluqueria → estilo urbano, bold, blanco y negro o contrastes fuertes
- demo-tienda-ropa → estilo minimalista, editorial, mucho whitespace
- demo-gimnasio → estilo energético, dark mode, tipografía sans fuerte
- demo-estudio-contable → estilo profesional, claro, confianza y seriedad

Cada demo tiene su propio estilo visual. No aplicar un estilo genérico.

---

## Páginas base de cada web
1. Inicio (Hero + propuesta de valor + CTA)
2. Servicios o Menú o Productos (según rubro)
3. Nosotros / Historia
4. Galería o Portfolio (según rubro)
5. Contacto (formulario + mapa + WhatsApp)

---

## Performance y buenas prácticas
- Imágenes: usar WebP cuando sea posible, lazy loading en imágenes
- Fonts: máximo 2 familias tipográficas por proyecto
- Sin dependencias externas innecesarias
- Accesibilidad básica: alt en imágenes, contraste suficiente, focus visible

---

## Lo que NO hacer
- No instalar npm packages sin consultarlo
- No usar frameworks CSS (Bootstrap, Tailwind) sin consultarlo
- No generar backend si no es estrictamente necesario
- No agregar módulos no solicitados
- No usar fuentes de Google Fonts con más de 2 variantes de peso por familia
- No sobrecomplicar: si algo puede hacerse con CSS puro, no usar JS
