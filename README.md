# Workty

# PRODUCT REQUIREMENTS DOCUMENT (PRD)

## Proyecto

Talent Radar AI

## Visión

Construir una plataforma web impulsada por inteligencia artificial que ayude a profesionales a descubrir oportunidades laborales reales mediante una investigación profunda de Internet.

La plataforma debe actuar como un headhunter profesional, no como un buscador tradicional de empleo.

No debe generar empleos ficticios.

No debe inventar empresas.

No debe inventar enlaces.

Toda vacante mostrada debe existir realmente y enlazar a la publicación oficial.

---

# Objetivo principal

El usuario ingresa información sobre su perfil profesional o sube su currículum.

La IA comprende su experiencia.

Después investiga cientos de fuentes públicas.

Finalmente muestra únicamente oportunidades reales con alta compatibilidad.

---

# Usuarios

Profesionales.

Freelancers.

Creativos.

Diseñadores.

Ingenieros.

Desarrolladores.

Especialistas en marketing.

Administrativos.

Cualquier persona buscando empleo.

---

# Restricción importante

NO quiero sistema de registro.

NO quiero login.

NO quiero cuentas.

Toda la plataforma debe funcionar inmediatamente.

Toda la información debe existir únicamente durante la sesión actual.

No guardar datos personales de forma permanente.

---

# Flujo

## Landing

Hero moderno.

Explicación.

Beneficios.

Cómo funciona.

Botón

"Encontrar oportunidades"

---

## Formulario

Permitir ingresar:

Profesión

Especialidad

Experiencia

Años

Idiomas

Tecnologías

Herramientas

Software

Habilidades

Sectores

Nivel académico

Certificaciones

Ubicación

Modalidad

Salario esperado

LinkedIn

GitHub

Portafolio

También permitir subir:

PDF

DOCX

Si existe CV:

extraer automáticamente la información.

Si existe formulario:

combinar ambos.

---

# Comprensión del perfil

La IA no debe buscar únicamente el puesto indicado.

Debe inferir automáticamente cargos relacionados.

Ejemplo

Director Creativo

↓

Creative Director

Creative Lead

Creative Strategist

Brand Designer

Creative Producer

Art Director

Visual Designer

Creative Consultant

Head of Design

Visual Storyteller

etc.

---

# Investigación

Buscar oportunidades reales utilizando APIs oficiales cuando estén disponibles y, en caso contrario, servicios que permitan obtener ofertas públicas de forma fiable.

Priorizar:

Google Jobs

Greenhouse

Lever

Ashby

Workday

Wellfound

RemoteOK

We Work Remotely

Remotive

LinkedIn Jobs (si la integración lo permite)

Indeed (si la integración lo permite)

Career Pages oficiales

Sitios oficiales de empresas

No generar empleos mediante IA.

La IA solamente debe analizar los resultados obtenidos.

---

# Validación

Antes de mostrar una vacante verificar:

Existe URL.

Responde correctamente.

La empresa coincide.

El puesto coincide.

La publicación sigue activa.

Si falla cualquiera:

No mostrarla.

---

# Resultados

Cada empleo debe mostrar:

Empresa

Cargo

Ubicación

Modalidad

Salario

Tipo de contrato

Fecha

Fuente

URL oficial

Botón

Ver fuente

El botón debe abrir exactamente la publicación oficial.

Nunca la página principal.

Nunca una búsqueda.

Nunca una URL ficticia.

---

# Match

Calcular automáticamente:

Compatibilidad

Experiencia

Skills

Tecnologías

Idiomas

Ubicación

Industria

Salario

Nivel

Mostrar un porcentaje del 1 al 100.

---

# Explicación

Para cada vacante explicar:

Por qué coincide.

Qué habilidades coinciden.

Qué habilidades faltan.

Qué tan competitivo sería el candidato.

---

# Filtros

Ubicación

Empresa

Modalidad

Industria

Tecnologías

Nivel

Salario

Fecha

Porcentaje de Match

---

# Analizador de CV

Agregar una sección independiente.

Título

Analiza y Optimiza tu Currículum

Permitir subir:

PDF

DOCX

Después analizar automáticamente.

Mostrar:

Puntuación del 1 al 10.

Compatibilidad ATS.

Fortalezas.

Debilidades.

Errores.

Palabras clave faltantes.

Problemas de formato.

Recomendaciones.

---

# Optimización del CV

Generar automáticamente una nueva versión optimizada.

No inventar experiencia.

No inventar empresas.

No inventar logros.

Solo mejorar:

Redacción.

Formato.

Orden.

Palabras clave.

Compatibilidad ATS.

Usar verbos de acción.

Usar métricas cuando ya existan.

---

# Comparación

Mostrar:

Versión original.

Versión optimizada.

Resaltar cambios.

---

# Descarga

Permitir descargar el CV optimizado en:

PDF

DOCX

---

# Dashboard

Mostrar:

Vacantes encontradas.

Distribución por país.

Distribución por salario.

Distribución por industria.

Promedio de Match.

Gráficos modernos.

---

# Diseño

Inspirarse en:

Linear.

Notion.

Stripe.

Vercel.

Arc Browser.

Modo claro.

Modo oscuro.

Mucho espacio en blanco.

Animaciones suaves.

Responsive.

---

# Tecnologías sugeridas

Frontend:

React

Next.js

TypeScript

Tailwind CSS

shadcn/ui

Backend:

Node.js

Base de datos temporal o almacenamiento en memoria para la sesión.

Integración con OpenAI para el análisis del perfil y del CV.

Integraciones con APIs oficiales para obtener vacantes reales.

---

# Criterios de aceptación

La plataforma solo estará terminada cuando:

✓ El usuario pueda usarla sin crear una cuenta.

✓ Pueda subir un CV.

✓ La IA comprenda su perfil.

✓ El sistema encuentre vacantes reales.

✓ Todas las vacantes tengan enlaces oficiales funcionales.

✓ El botón "Ver fuente" abra la publicación exacta.

✓ Ninguna oferta sea inventada.

✓ El CV pueda analizarse y optimizarse.

✓ El usuario pueda descargar la versión mejorada del CV.

✓ Toda la plataforma compile sin errores.

✓ La experiencia sea fluida, moderna y profesional.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://radar-career-ai.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/fb45cc52-d0c0-40e9-8f3e-244d8c77627a).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
