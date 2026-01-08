# Career Chatbot 🤖

Un chatbot conversacional inteligente que actúa como tu representante profesional personal, respondiendo preguntas sobre tu carrera, experiencia y habilidades usando tecnología de IA.

## ✨ Características

- 💬 **Chat conversacional** interactivo usando Gradio
- 🧠 **IA potente** con Google Gemini 2.5 Flash
- 📧 **Registro de contactos** automático mediante Pushover
- 📝 **Preguntas no respondidas** registradas para seguimiento
- 🔧 **Tool calling** para interacciones dinámicas con el mundo real
- 📄 **Contexto personalizado** basado en tu perfil de LinkedIn y resumen personal

## 🛠️ Tecnologías Utilizadas

- **Python 3.12+**
- **Gradio** - Interfaz de usuario web
- **Google Gemini API** - Modelo de lenguaje
- **PyPDF** - Lectura de archivos PDF
- **Pushover** - Notificaciones push
- **OpenAI SDK** - Cliente compatible con Gemini

## 📋 Requisitos Previos

- Python 3.12 o superior
- Cuenta de Google con API key de Gemini
- Cuenta de Pushover (opcional, para notificaciones)
- Archivo PDF de tu perfil de LinkedIn

## 🚀 Instalación

1. **Clona este repositorio:**
   ```bash
   git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   cd TU_REPOSITORIO
   ```

2. **Instala las dependencias:**
   ```bash
   pip install -r requirements.txt
   ```
   
   O si usas `uv`:
   ```bash
   uv pip install -r requirements.txt
   ```

3. **Configura las variables de entorno:**
   
   Crea un archivo `.env` en la raíz del proyecto con:
   ```env
   GOOGLE_API_KEY=tu_clave_de_gemini_aqui
   PUSHOVER_USER=tu_usuario_de_pushover
   PUSHOVER_TOKEN=tu_token_de_pushover
   ```

## 📁 Estructura del Proyecto

```
.
├── app.py              # Aplicación principal
├── me/                 # Carpeta con información personal
│   ├── linkedin.pdf   # PDF de tu perfil de LinkedIn
│   └── summary.txt    # Resumen personal en texto
├── requirements.txt    # Dependencias del proyecto
└── README.md          # Este archivo
```

## ⚙️ Configuración

1. **Obtén tu API Key de Google Gemini:**
   - Visita [Google AI Studio](https://aistudio.google.com/)
   - Crea una API key
   - Agrega `GOOGLE_API_KEY` a tu archivo `.env`

2. **Configura Pushover (opcional):**
   - Visita [Pushover.net](https://pushover.net/)
   - Crea una cuenta y una aplicación
   - Agrega `PUSHOVER_USER` y `PUSHOVER_TOKEN` a tu `.env`

3. **Prepara tus archivos personales:**
   - Coloca tu perfil de LinkedIn descargado como PDF en `me/linkedin.pdf`
   - Crea `me/summary.txt` con un resumen sobre ti

4. **Personaliza el nombre:**
   - Edita `app.py` línea 84 y cambia `self.name = "Camila Cardenal"` por tu nombre

## 🎯 Uso

Ejecuta la aplicación:

```bash
python app.py
```

O con `uv`:

```bash
uv run app.py
```

Luego abre tu navegador en la URL que aparece (típicamente `http://127.0.0.1:7860`).

## 🔧 Funcionalidades

### Tool Calling

El chatbot utiliza dos herramientas principales:

1. **`record_user_details`** - Registra cuando un usuario quiere ponerse en contacto y proporciona su email
2. **`record_unknown_question`** - Registra preguntas que no pudo responder para seguimiento posterior

Ambas herramientas envían notificaciones push a través de Pushover.

### Flujo de Conversación

1. El usuario hace una pregunta
2. El chatbot procesa usando el contexto de LinkedIn y el resumen personal
3. Si no conoce la respuesta, la registra automáticamente
4. Si el usuario quiere contactar, registra su información

## 📦 Despliegue

Este proyecto se puede desplegar en:
- **HuggingFace Spaces** - Usando `gradio deploy`
- **Railway** - Para despliegue rápido
- **Render** - Alternativa gratuita
- **Tu propio servidor** - Con Docker o directamente

### Despliegue en HuggingFace Spaces

```bash
gradio deploy
```

Recuerda configurar los secrets en HuggingFace:
- `GOOGLE_API_KEY`
- `PUSHOVER_USER`
- `PUSHOVER_TOKEN`

## 🔒 Seguridad

⚠️ **IMPORTANTE:** Nunca subas tu archivo `.env` a GitHub. Está incluido en `.gitignore` por seguridad.

Las API keys son información sensible que debe mantenerse privada.

## 📝 Licencia

Este proyecto es de código abierto. Siéntete libre de usarlo y modificarlo según tus necesidades.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Siéntete libre de hacer un fork y enviar un pull request.

## 📞 Contacto

Para preguntas o sugerencias, abre un issue en este repositorio.

---

**Desarrollado con ❤️ usando Agentic AI**

