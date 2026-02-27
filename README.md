# Clínica Vida Plena - Landing Page de Alta Conversión 🏥

Un proyecto de portafolio centrado en crear una experiencia de usuario (UX) médica impecable y enfocada en maximizar la tasa de conversión (CRO). Se diseñó para resolver problemas reales del sector sanitario: la pérdida de citas de control de pacientes crónicos y la necesidad de atención primaria ágil.

## 🚀 Propósito del Proyecto

El objetivo principal de esta Landing Page de una sola página (One-Page) es guiar al paciente a través de un embudo claro basado en la metodología PAS/AIDA. Aborda el "dolor" del usuario (síntomas persistentes, falta de seguimiento, pérdida de dinero por estudios repetidos) y ofrece una solución concreta: **"Evaluación inicial de 15 minutos + plan de próximos pasos médicos"**.

## 🛠️ Tecnologías y Arquitectura

- **Estructura Semántica:** HTML5 (Accesibilidad WCAG AA, roles ARIA en Formularios y Acordeones FAQ).
- **Estilos y UI:** Tailwind CSS (Mobile-First, diseño limpio y de confianza médica utilizando colores _Primary #2563EB_ y _Success #10B981_).
- **Interactividad:** Vanilla JavaScript (ES6+).
- **Optimización SEO Local:** Inclusión de etiquetas Meta estructuradas (Open Graph) y Schema.org JSON-LD tipo `MedicalBusiness`.

## 🧠 Características Principales (UX/UI & CRO)

1.  **Jerarquía Visual Clara:** Hero section enfocada en dolor/síntoma con 3 variantes preparadas para Test A/B.
2.  **Sticky CTA Móvil:** Barra inferior flotante que aparece condicionalmente (IntersectionObserver) tras pasar el 30% del scroll para incentivar el agendamiento instantáneo.
3.  **Filtrado Dinámico en Formulario:** Selector que adapta las opciones de 'Motivo de Consulta' dinámicamente según el 'Área Médica' previamente elegida.
4.  **Sistema de Tracking Preparado:** 12 micro-eventos de la interfaz instrumentados mediante llamadas JS para facilitar su inyección a Datalayer/Google Tag Manager (Ej: `view_hero`, `scroll_50`, `click_cta_whatsapp`, `form_submit_attempt`).
5.  **Micro-Interacciones:** Respuestas asíncronas simuladas en el formulario y feedback inmediato ARIA-LIVE en errores.

## 📂 Visión General del Código

El enfoque ha sido mantener 0 dependencias complejas o pesadas en el Frontend para lograr un _Core Web Vitals_ óptimo. Todo reside en un archivo `index.html` altamente organizado que se ejecuta instantáneamente en cualquier entorno.
