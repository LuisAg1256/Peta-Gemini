# Reporte de Impacto UX/UI y Arquitectura en SAMR-IA

Este documento consolida la información crucial sobre cómo las decisiones de diseño de Experiencia de Usuario (UX) e Interfaz de Usuario (UI) han moldeado el código de la plataforma clínica SAMR-IA. Está diseñado para respaldar tu rol como especialista UX/UI en presentaciones y revisiones técnicas, justificando el *por qué* detrás de cada decisión.

---

## 1. Conexión Frontend - Backend desde la Perspectiva UX/UI

Tu trabajo visual y de experiencia se conecta directamente con la lógica del servidor (Backend - Django) para cobrar vida.

*   **Renderizado Condicional (Personalización):** En el archivo base (`templates/base.html`), la barra de navegación y los botones cambian dinámicamente según el rol (`{% if user.tipoUsuario == 'PACIENTE' %}`). Esto garantiza que el usuario solo vea lo que necesita (reduciendo carga cognitiva) basándose en los datos que el backend provee.
*   **Feedback Inmediato (Toasts):** La plataforma utiliza el framework de `messages` de Django, conectado a *Toasts* flotantes de Bootstrap en la esquina superior derecha. Esto permite comunicar éxitos o errores (ej. "Contraseña incorrecta") de forma elegante y no intrusiva, sin recargar la página abruptamente.
*   **Interacciones Asíncronas (Chatbot):** El frontend (HTML + CSS + `chatbot.js`) captura los inputs del usuario y se comunica vía peticiones HTTP con el backend (`core/views.py` y `urls.py`). El backend procesa esto mediante IA y devuelve la respuesta, la cual es renderizada dinámicamente en el DOM sin bloquear la experiencia del usuario.

---

## 2. Paleta de Colores y Estilos (Design System)

Las decisiones de color (`static/css/styles.css`) no son arbitrarias; están diseñadas para un entorno clínico moderno.

*   **Fondo Principal (`--primary-color: #0b1120` / `--secondary-color: #111827`):** Un modo oscuro nativo (Dark Navy). **¿Por qué?** Reduce la fatiga visual de los médicos que pasan largas horas frente a la pantalla y transmite una sensación de tecnología avanzada, premium y "limpia".
*   **Acento Clínico (`--accent-color: #10b981`):** Verde Esmeralda. **¿Por qué?** En la psicología del color, el verde transmite salud, vitalidad, éxito y seguridad. Se usa para llamadas a la acción primarias (botones de "Aceptar", estado "Activo").
*   **Alertas (`--danger-color: #ef4444`):** Rojo intenso. **¿Por qué?** Atrae atención inmediata. Se usa para acciones destructivas (cerrar sesión) o feedback de error en formularios (como se ve en la vista de registro).
*   **Efecto "Glassmorphism" (`backdrop-filter: blur(20px)`):** Se aplica en la barra lateral y tarjetas (`glass-card`). **¿Por qué?** Crea jerarquía visual y profundidad sin usar sombras pesadas, manteniendo una interfaz ligera y moderna.

---

## 3. Normativas, Estándares e ISOs Implementadas

Como especialista UX/UI, parte de tu responsabilidad es diseñar interfaces que cumplan con estándares de seguridad, ya que la confianza del usuario es primordial en salud.

*   **ISO 27001 (Gestión de Seguridad de la Información):** 
    *   **Implementación:** Está codificada en `core/middleware.py` y `core/views.py`.
    *   **¿Por qué lo usamos?** Para garantizar la trazabilidad. Todo intento de acceso no autorizado y cada transacción importante se registra en un *AuditLog* (quién, qué, cuándo, desde dónde). La interfaz no expone esta complejidad, pero el diseño debe prever flujos de error seguros sin filtrar información sensible del servidor.
*   **Protección de Datos PII (US-4.1) / Cumplimiento estilo HIPAA/GDPR:**
    *   **Implementación:** En `core/views.py` se tokeniza/enmascara información sensible (Nombre, Apellidos, DNI).
    *   **Impacto UX:** El diseño visual asegura que durante la teleconsulta, la información mostrada sea solo la estrictamente necesaria, y los datos estén encriptados en tránsito y reposo.

---

## 4. Trazabilidad de Historias de Usuario (US) en el Código

Tus diseños de Historias de Usuario están inyectados en la lógica del código. Aquí tienes los respaldos:

### US-1.1: Registro de Perfil de Paciente
*   **Ubicación:** `templates/auth/registro.html`
*   **Justificación UX/UI:** Se utilizó un diseño de cuadrícula espaciada (`row g-3`) para evitar la sobrecarga cognitiva al pedir antecedentes básicos y alergias. Se usan alertas rojas (`text-danger`) para validación visual de campos obligatorios.

### US-1.4 & US-4.5: Bot Conversacional y Seguimiento de Alertas
*   **Ubicación:** `templates/base.html`, `static/css/styles.css`, `static/js/chatbot.js`, `core/views.py`.
*   **Justificación UX/UI:** Se diseñó como un botón flotante y una ventana emergente (`chatbot-window`) en la esquina inferior derecha. **¿Por qué?** Permite al paciente interactuar con la IA sin perder el contexto de la página actual ni interrumpir su navegación. Incluye un botón de micrófono para accesibilidad (comandos de voz).
*   **Offline-First (US-1.6):** Implementado con ServiceWorkers (`sw.js`). Si el paciente pierde conexión, el diseño (y el script) permite guardar el estado localmente para no frustrar al usuario.

### US-3.2 & US-3.4: Teleconsulta Síncrona y Explicabilidad de la IA
*   **Ubicación:** `templates/panel_medico.html`
*   **Justificación UX/UI:** La pantalla se estructuró jerárquicamente. El streaming de video y las acciones principales (como recetar) tienen prioridad central.
*   **El "Resumen de IA (RAG)":** Se colocó estratégicamente en la mitad izquierda del panel de acciones. **¿Por qué?** Para que el especialista pueda leer rápidamente la sugerencia de la IA sin tener que apartar la vista de los controles principales del paciente, mejorando el tiempo de respuesta.

### US-3.6 & US-4.4: Firma Electrónica e IoT
*   **Impacto en Interfaz:** El botón de firma electrónica solo se habilita (y el backend lo valida) si el usuario tiene el rol de "Médico Especialista". La interfaz debe comunicar claramente este permiso. El sistema también está preparado (US-4.4) para ingerir telemetría de biosensores.

---

## Resumen para tu Presentación

Si te preguntan **"¿Cómo impactó tu rol en la codificación?"**, tu respuesta debe ser:

> *"Mi diseño de UX/UI definió la arquitectura del frontend y las restricciones del backend. Las decisiones de diseño (como la ventana flotante del bot o el dashboard del especialista) dictaron cómo Django debía estructurar las plantillas HTML y qué datos (contexto) debía enviar el servidor. Además, apliqué psicología del color (verde clínico, modo oscuro) para reducir la fatiga visual de los doctores, y me aseguré de que el flujo de usuario contemplara los requisitos de la ISO 27001 y la privacidad de datos (PII), conectando la experiencia visual con la seguridad del backend."*
