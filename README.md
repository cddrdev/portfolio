# Portfolio · Carlos de Diego Rodríguez

Mi portfolio personal, donde reúno mis proyectos, experiencia profesional, tecnologías y formación como desarrollador full stack junior.

Desarrollado con **React y Vite**, con una interfaz adaptable a móvil y escritorio, contenido en español e inglés y temas claro y oscuro.

[Ver portfolio](https://portfolio-carlos-de-diego.netlify.app/) · [Repositorio](https://github.com/cddrdev/portfolio) · [LinkedIn](https://www.linkedin.com/in/carlos-de-diego-70406527b) · [Contacto](mailto:cddrdev@outlook.es)

## Características

- Secciones de presentación, proyectos, experiencia, tecnologías, formación, idiomas y contacto.
- Cambio entre español e inglés, con la elección guardada en el navegador.
- Tema claro y oscuro: sigue la preferencia del sistema hasta que el usuario elige uno.
- Navegación por secciones y menú adaptable para pantallas pequeñas.
- Animaciones y transiciones que respetan la preferencia de movimiento reducido.
- Navegación con teclado, enlace para saltar al contenido y estados de foco visibles.
- Título y metadatos de descripción y redes sociales adaptados al idioma seleccionado.
- Google Analytics 4 opcional, con aceptación, rechazo y retirada del consentimiento.
- Fuentes alojadas en el propio sitio e imagen de perfil en formato WebP.

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Interfaz | React 19, JavaScript y JSX |
| Estilos | CSS con variables, media queries y animaciones |
| Desarrollo y compilación | Vite 8 y npm |
| Pruebas | Playwright y axe-core |
| Análisis estático | Oxlint |
| Integración continua | GitHub Actions |
| Despliegue | Netlify |

## Ejecutar en local

Requiere **Node.js 22.12 o posterior** y npm. La integración continua y el despliegue están configurados para Node.js 22.

```bash
git clone https://github.com/cddrdev/portfolio.git
cd portfolio
npm ci
npm run dev
```

Abre la dirección que indique Vite en la terminal, normalmente `http://localhost:5173`.

## Comandos

| Comando | Función |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Genera la versión de producción en `dist/`. |
| `npm run preview` | Sirve la compilación de producción para revisarla en local. |
| `npm run lint` | Analiza el código con Oxlint. |
| `npm test` | Ejecuta las pruebas de Playwright. |

## Organización del proyecto

| Ruta | Contenido |
| --- | --- |
| `src/components/` | Componentes de las secciones, navegación y consentimiento de analítica. |
| `src/data/es.js` y `src/data/en.js` | Textos, proyectos, experiencia, formación y enlaces en cada idioma. |
| `src/hooks/` | Gestión de preferencias y detección de secciones visibles. |
| `src/lib/analytics.js` | Consentimiento y medición de visitas y clics. |
| `src/assets/` | Imágenes del portfolio. |
| `src/index.css` y `src/motion.css` | Estilos globales, temas y animaciones. |
| `public/` | Favicon, iconos y aplicación inicial de preferencias. |
| `tests/` | Pruebas automatizadas. |
| `security.config.js` | Cabeceras de seguridad compartidas por la compilación y la vista previa. |
| `.github/workflows/ci.yml` | Comprobaciones automáticas en cada push y pull request. |

El contenido se mantiene separado de los componentes. Para actualizar proyectos, experiencia o enlaces, edita los archivos de ambos idiomas en `src/data/`.

## Pruebas y calidad

Instala Chromium para Playwright antes de ejecutar las pruebas por primera vez:

```bash
npx playwright install chromium
npm run lint
npm test
```

En Linux, si faltan dependencias del navegador, utiliza `npx playwright install --with-deps chromium`.

La suite comprueba navegación, preferencias de idioma y tema, consentimiento de analítica, accesibilidad y medidas de seguridad en vistas de escritorio y móvil. Playwright compila y levanta su propio servidor de pruebas automáticamente.

GitHub Actions ejecuta la auditoría de dependencias, el análisis estático, las pruebas y la compilación. Si una ejecución falla, conserva los resultados de Playwright como artefacto.

## Analítica y privacidad

Para configurar Google Analytics 4 en producción, define esta variable en el entorno de despliegue o en un archivo `.env.production.local` en la raíz:

```dotenv
VITE_GA_MEASUREMENT_ID=G-XXXXXXXXXX
```

Sustituye el valor por tu identificador de medición. Para desactivar la analítica y su aviso, establece la variable con un valor vacío. Los cambios requieren volver a compilar.

El script de Google se carga únicamente después de aceptar el consentimiento. La elección se recuerda durante 180 días y puede cambiarse desde **Preferencias de privacidad**, en el pie de página. Retirar el permiso detiene nuevas mediciones y elimina las cookies de analítica accesibles desde el sitio.

La configuración de Netlify desactiva la analítica en las vistas previas de despliegue y en los despliegues de ramas.

## Compilación y despliegue

El portfolio está publicado en **Netlify** y es accesible públicamente desde [portfolio-carlos-de-diego.netlify.app](https://portfolio-carlos-de-diego.netlify.app/).

```bash
npm run build
npm run preview
```

La aplicación se publica como sitio estático a partir de la carpeta `dist/`. El archivo `netlify.toml` incluye esta configuración:

| Ajuste | Valor |
| --- | --- |
| Versión de Node.js | `22` |
| Comando de compilación | `npm run build` |
| Directorio de publicación | `dist` |

La compilación genera `dist/_headers` con la política de seguridad de contenido (CSP) y las demás cabeceras definidas en `security.config.js`. Si utilizas otro proveedor, aplica también estas cabeceras en su configuración.

## Autor

**Carlos de Diego Rodríguez** · Desarrollador full stack junior.

- [GitHub](https://github.com/cddrdev)
- [LinkedIn](https://www.linkedin.com/in/carlos-de-diego-70406527b)
- [cddrdev@outlook.es](mailto:cddrdev@outlook.es)
