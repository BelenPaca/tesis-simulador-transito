# TransiAI Frontend: Interfaz Web del Asistente Legal de Tránsito

## Descripción
Cliente web desarrollado en Vue.js 3 y Vite para la plataforma TransiAI. Permite realizar consultas en lenguaje natural sobre la normativa ecuatoriana de tránsito (COIP, LOTTTSV, Reglamento General, Código del Trabajo, Constitución y COGEP), adjuntar informes periciales en PDF y recibir respuestas fundamentadas en tiempo real mediante Server-Sent Events (SSE).

---

## Funcionalidades Principales

- **Chat en Tiempo Real (SSE):** Renderizado progresivo de respuestas con edición de mensajes, copiado limpio y reintento automático ante errores de red o saturación.
- **Analizador de Infracciones y Citas Legales:** Visualización de nivel de gravedad (Leve, Grave, Muy Grave) y pastillas de artículos recuperados directamente del motor RAG.
- **Normativa Legal Embebida:** Acceso directo desde la interfaz a los seis cuerpos legales oficiales vigentes en formato PDF.
- **Gestión Documental e Historial:** Carga de archivos PDF/texto para análisis pericial, persistencia de conversaciones con inicio de sesión mediante Google y consulta del modelo de IA activo (`/api/model-info`).

---

## Entornos de Operación

### 1. Producción en la Nube (Cloudflare)
- Desplegado en Cloudflare Workers / Pages sobre la red perimetral Edge con enrutamiento SPA (`wrangler.json`).
- URL pública: `https://tesis-simulador-transito-front.bapaca.workers.dev/chat`
- Conexión automática hacia el backend desplegado en Render a través de `src/config.js`.

### 2. Ejecución Local
- En modo desarrollo, `src/config.js` enruta las peticiones `/api/*` al proxy de Vite hacia el backend local.

---

## Instalación y Ejecución

```bash
# Instalar dependencias
npm install

# Ejecutar servidor de desarrollo local
npm run dev

# Compilar paquete optimizado para producción
npm run build
```

---

## Licencia y Uso Académico
Proyecto desarrollado como trabajo de titulación e investigación académica. Todos los derechos reservados.
