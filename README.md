# Landing Page - Design Thinking Avanzado
Curso de posgrado de 6 semanas (48 horas) para formular, diseñar y validar soluciones innovadoras centradas en el ser humano.

## 📋 Descripción
Landing page completa para el curso "Design Thinking Avanzado: De la Empatía Estratégica a la Innovación Validada". Incluye:
- Presentación hero con título principal y llamada a la acción
- Sección "¿Por qué este curso?" con 3 tarjetas de valor
- Sílabus completo con los 6 módulos y horas asignadas
- Sección para docentes con estructura de clase y rúbrica de evaluación
- Formulario de inscripción
- Footer con información de contacto

## 🛠️ Estructura de Archivos
```
design-thinking-landing/
├── index.html        # Página principal
├── styles.css        # Estilos visuales
├── scripts.js        # Interactividad básica
└── README.md         # Esta documentación
```

## 🚀 Despliegue en GitHub Pages

### Paso 1: Crear repositorio
1. Ve a https://github.com y crea un nuevo repositorio llamado `design-thinking-landing` (o el nombre que prefieras)
2. No inicialices con README, .gitignore o license (dejarlo vacío)

### Paso 2: Subir archivos
Opción A - Usando la interfaz web de GitHub:
1. Entra al repositorio recién creado
2. Haz clic en "Add file" → "Create new file"
3. Copia el contenido de `index.html` y créalo en la raíz
4. Repite para `styles.css` y `scripts.js`

Opción B - Usando Git CLI:
```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/tu-repositorio.git
cd tu-repositorio

# Copiar los archivos de la landing page
# Mover index.html, styles.css, scripts.js a la carpeta raíz

# Agregar y hacer commit
git add .
git commit -m "Add landing page for Design Thinking course"

# Hacer push
git push origin main
```

### Paso 3: Configurar GitHub Pages
1. En el repositorio de GitHub, haz clic en la pestaña "Settings"
2. En el menú lateral izquierdo, selecciona "Pages"
3. En la sección "Source", elige la rama `main` (o `master`) y la carpeta `/ (root)`
4. Espera unos segundos - GitHub mostrará un enlace verde "Your site is ready at https://tususuario.github.io/tu-repositorio/"

### Paso 4: Acceder al sitio
Una vez configurado, tu landing page estará disponible en:
`https://tususuario.github.io/tu-repositorio/`

## 📱 Personalización

### Cambiar el curso/nombre
Edita el archivo `index.html` y busca:
- `<h1>Design Thinking Avanzado: De la Empatía Estratégica a la Innovación Validada</h1>`
- Reemplaza el texto por el nombre de tu curso

### Modificar el sílabus
En la sección `.syllabus-grid` de `styles.css` y `index.html`, puedes:
- Agregar/quitar tarjetas `.syllabus-card`
- Cambiar los títulos de los módulos
- Modificar las horas asignadas

### Cambiar colores
En `styles.css`, modifica las variables CSS al inicio:
```css
:root {
    --primary-color: #TU_COLOR;
    --secondary-color:#TU_COLOR;
    --accent-color: #TU_COLOR;
    --light-bg: #TU_COLOR_FONDO;
}
```

## 🎯 Características

### Diseño Responsivo
- Se adapta perfectamente a móviles, tablets y escritorio
- Menú hamburguesa para pantallas < 768px
- Grid system fluido que se ajusta automáticamente

### Accesibilidad
- Contraste de colores adecuado
- Navegación por teclado compatible
- Etiquetas semánticas HTML5

### Rendimiento
- Archivos ligeros (HTML < 10KB, CSS < 6KB, JS < 3KB)
- No depende de frameworks externos
- Carga rápida en cualquier conexión

## 📄 Licencia
Este proyecto está bajo la licencia MIT. Puedes usar, modificar y distribuir libremente para fines educativos.

## 👨‍🏫 Autor
Curso diseñado basado en la especificación académica completa verificada con 22 fuentes APA 7 y 6 módulos estructurados con rigor científico.

---
Generado el 25 de diciembre de 2026.