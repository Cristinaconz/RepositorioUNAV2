# Alumni ETSAUN — Directorio de Compañeros

Directorio web de alumni de los másteres de Arquitectura, Real Estate y Sostenibilidad de la Escuela de Arquitectura de la Universidad de Navarra.

## Másteres incluidos

- **MUA** — Máster Universitario en Arquitectura
- **MRE** — Máster en Estrategia y Negocio Inmobiliario / Real Estate
- **MDGAE** — Máster en Diseño y Gestión Ambiental de Edificios
- **MUA+MRE** — Doble Máster Arquitectura + Real Estate
- **MUA+MDGAE** — Doble Máster Arquitectura + Sostenibilidad
- **MTDA** — Máster en Teoría y Diseño Arquitectónico
- **MFP Sostenibilidad** — Máster de Formación Permanente en Sostenibilidad

## Cómo funciona

1. **Directorio**: Los alumni aparecen en tarjetas con foto, empresa, ciudad y máster
2. **Búsqueda**: Campo de búsqueda en tiempo real
3. **Filtros**: Filtrar por máster haciendo clic en los tags
4. **Registro**: Los compañeros rellenan el formulario "Únete", que crea una Issue en GitHub
5. **Aprobación**: Tú revisas la Issue, copias el JSON y lo añades a `contacts.json`

## Setup en GitHub Pages

### 1. Crear repositorio
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/TU-USUARIO/alumni-etsaun.git
git push -u origin main
```

### 2. Configurar GitHub Pages
- Ve a **Settings → Pages**
- Source: **Deploy from a branch**
- Branch: `main` / `/ (root)`
- Guardar

### 3. Configurar el repo en index.html
Abre `index.html` y cambia esta línea:
```javascript
const GITHUB_REPO = 'TU-USUARIO/TU-REPO'; // ← Tu usuario/repo real
```

### 4. Crear label en GitHub (opcional)
Ve a **Issues → Labels** y crea el label `nuevo-alumni` para organizar las solicitudes.

## Añadir un nuevo alumni

Cuando alguien rellena el formulario, se crea una Issue con el JSON listo para copiar:

1. Ve a la Issue en GitHub
2. Copia el bloque JSON
3. Abre `contacts.json`
4. Añade el JSON al array (antes del `]` final, con una coma)
5. Haz commit y push
6. GitHub Pages se actualiza automáticamente

## Archivos

```
├── index.html      # App completa (HTML + CSS + JS)
├── contacts.json   # Datos de los alumni
└── README.md       # Este archivo
```

## Personalización

### Añadir más másteres
En `index.html`, busca el `<select>` del formulario y el objeto `MASTERS` en el JavaScript.

### Cambiar colores
Las variables CSS están al inicio del `<style>`. El color principal (`--accent: #8b2c2c`) es un granate inspirado en los colores de la UNAV.

### Quitar ejemplos
Sustituye el contenido de `contacts.json` por un array vacío `[]` o con tus datos reales.
