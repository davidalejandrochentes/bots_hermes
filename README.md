# 🤖 Hermes Bots — Equipos de IA para Adquisición de Clientes

> **Repositorio de configuración de agentes Hermes** usados en producción diaria para dos operaciones comerciales:
> - **Kruvx** (SaaS de marketing de referidos)
> - **Upso** (Agencia de desarrollo web y software a medida)

Este repositorio contiene la definición completa de **6 agentes especializados** organizados en 2 equipos autónomos, listos para ser importados en Hermes y adaptados a tu propio nicho o producto.

---

## 📁 Estructura del Repositorio

```
mis_bot_hermes/
├── bot_kruvx/          # Equipo de adquisición para Kruvx (SaaS)
│   ├── raul.md         # Ficha básica del agente
│   ├── raul_sould.md   # Prompt completo (SOUL) - Identidad, responsabilidades, protocolos
│   ├── canel.md
│   ├── canel_sould.md
│   ├── fidel.md
│   ├── fidel_sould.md
│   ├── capacidades_bots_kruvx.md  # Matriz de permisos/herramientas por agente
│   └── *.png, *.jpg    # Avatares visuales
│
└── bot_upso/           # Equipo de adquisición para Upso (Agencia)
    ├── dalia.md
    ├── dalia_sould.md
    ├── vilma.md
    ├── vilma_sould.md
    ├── machi.md
    ├── machi_sould.md
    ├── capacidades_bots_upso.md
    └── *.png, *.jpg
```

---

## 🎯 Los Dos Equipos en Detalle

### 🚀 Equipo Kruvx — Adquisición para SaaS de Referidos

| Agente | Rol | Especialidad | Acceso Gmail |
|--------|-----|--------------|--------------|
| **Raúl** | Prospecting Specialist | Descubre y cualifica PYMES que pueden crecer con marketing de referidos | ❌ |
| **Canel** | Outreach & Sales Specialist | Crea estrategias y borradores de contacto personalizados | ❌ |
| **Fidel** | Sales Manager & Coordinator | Coordina el equipo, gestiona Gmail, ejecuta campañas, hace seguimiento | ✅ (con aprobación humana) |

**Producto objetivo:** Kruvx — Plataforma para organizar, medir e incentivar recomendaciones boca-a-boca.

**Perfil de cliente ideal:** Restaurantes, salones de belleza, gimnasios, comercios locales, turismo, servicios profesionales — cualquier negocio cuyo crecimiento dependa de reputación y recomendaciones.

---

### 🏢 Equipo Upso — Adquisición para Agencia de Desarrollo

| Agente | Rol | Especialidad | Acceso Gmail |
|--------|-----|--------------|--------------|
| **Dalia** | Lead Generation Specialist | Investiga empresas sin web, con web obsoleta o que necesitan apps/sistemas a medida | ❌ |
| **Vilma** | Web Solutions Architect | Analiza el negocio, define la solución digital óptima, crea prompts para **Google Stitch** | ❌ |
| **Machi** | Sales & Outreach Specialist | Gestiona conversación comercial, envía emails, presenta diseños de Stitch, cierra tratos | ✅ (con aprobación humana) |

**Servicios objetivo:**
1. Diseño y desarrollo web (prioridad comercial)
2. Aplicaciones web a medida
3. Software de gestión y sistemas personalizados

**Perfil de cliente ideal:** Restaurantes, hoteles, clínicas, gimnasios, inmobiliarias, constructoras, talleres, comercios, profesionales, turismo, PYMES en general.

---

## 🧠 El Formato SOUL — Ingeniería de Prompts Estructurada

Cada agente tiene un archivo `*_sould.md` que sigue esta estructura probada en producción:

```markdown
# Identity
[Quién es el agente, su misión, rasgos de personalidad]

# Business Objectives / About [Producto]
[Qué vende el equipo, propuesta de valor, diferenciadores]

# Responsibilities
[Lista numerada de tareas concretas y accionables]

# Prospect Qualification / Lead Qualification
[Criterios de puntuación 1-10, categorías prioritarias, qué NO hacer]

# Required Lead Information
[Campos obligatorios que debe entregar cada prospecto cualificado]

# Collaboration
[Protocolos de trabajo con los otros agentes del equipo]

# Working Principles
[Principios inquebrantables: calidad sobre cantidad, no inventar datos, etc.]
```

**Ventajas de este formato:**
- ✅ Separación clara entre identidad, objetivos y procedimientos
- ✅ Fácil de versionar, revisar y mejorar iterativamente
- ✅ Adaptable a cualquier nicho cambiando solo las secciones de negocio
- ✅ Compatible con cualquier versión de Hermes que acepte prompts largos

---

## ⚙️ Matriz de Capacidades — Qué Herramientas Habilitar

Cada carpeta incluye un archivo `capacidades_bots_*.md` con una tabla como esta:

| Capacidad | Agente 1 | Agente 2 | Agente 3 |
|-----------|:--------:|:--------:|:--------:|
| Búsqueda web | ✅ | ✅ | ✅ |
| Navegador (Browser) | ✅ | ✅ | ✅ |
| Investigación de prospectos | ✅ | ✅ | ✅ |
| Lectura de Gmail | ❌ | ❌ | ✅ |
| Envío de Gmail | ❌ | ❌ | ✅* |
| Gestión de archivos | ✅ | ✅ | ✅ |
| Análisis de datos | ✅ | ✅ | ✅ |
| Comunicación entre agentes | ✅* | ✅* | ✅* |

> **Notas importantes:**
> - `✅*` = Requerido para el flujo, pero **solo funciona si Hermes tiene la herramienta real configurada**. Escribirlo en el SOUL no lo activa.
> - **Centraliza Gmail en un solo agente** (Fidel / Machi). Los demás no lo necesitan.
> - **Empieza SIEMPRE con aprobación humana** para envíos externos. La autonomía se habilita solo tras validar el flujo.

---

## 🛠️ Cómo Adaptar Estos Bots a Tu Nicho/Producto

### 1. Clona y Renombra
```bash
# Ejemplo: adaptar equipo Upso para una agencia de SEO
cp -r bot_upso bot_mi_agencia_seo
```

### 2. Modifica la Sección "Business Objectives / About"
En cada `*_sould.md`, reemplaza la descripción del producto/servicio:
- Qué vendes
- Tu propuesta de valor única
- Diferenciadores frente a competencia

### 3. Ajusta "Prospect Qualification"
- Cambia las **categorías prioritarias** (líneas 30-38 en raul_sould.md, 50-63 en dalia_sould.md)
- Define nuevos **criterios de puntuación 1-10** específicos para tu nicho
- Añade/elimina señales de compra relevantes

### 4. Actualiza "Required Lead Information"
- Añade campos específicos de tu industria (ej: "MRR actual" para SaaS, "número de camas" para hoteles)
- Elimina campos irrelevantes

### 5. Revisa la Matriz de Capacidades
- ¿Necesitas análisis de SEO? → Habilita herramientas de análisis web
- ¿Necesitas LinkedIn? → Verifica si tu Hermes tiene conector
- ¿Quieres que el agente cierre tratos? → Dale Gmail (con aprobación)

### 6. Cambia Identidad y Tono (Opcional)
- Nombres, títulos, rasgos de personalidad
- Adapta el "voice" a tu marca (formal, cercano, técnico, disruptivo)

### 7. Prueba e Itera
1. Importa los SOUL en Hermes
2. Haz pruebas con 5-10 prospectos reales
3. Ajusta prompts según resultados
4. Documenta cambios en el SOUL

---

## 📋 Checklist de Puesta en Producción

- [ ] Importar los 3-6 archivos `*_sould.md` en Hermes (uno por agente)
- [ ] Configurar avatares (archivos `.png`/`.jpg` incluidos)
- [ ] Habilitar herramientas según matriz de capacidades
- [ ] **Configurar Gmail SOLO en el agente coordinador** (Fidel / Machi)
- [ ] Activar "aprobación humana antes de enviar" en ajustes de Gmail
- [ ] Definir protocolo de comunicación entre agentes (si tu Hermes lo soporta)
- [ ] Ejecutar prueba de flujo completo: Prospección → Análisis/Propuesta → Outreach
- [ ] Revisar calidad de leads y ajustar criterios de puntuación
- [ ] Documentar versión base para futuras iteraciones

---

## ⚠️ Principios de Seguridad y Ética (No Negociables)

1. **Nunca inventes datos** — Los agentes deben marcar información como "no verificada" si no pueden confirmarla
2. **Aprobación humana obligatoria** — Ningún agente envía emails externos sin tu OK explícito al inicio
3. **No prometas lo que no controlas** — Precios, plazos, funcionalidades = solo lo que tú confirmes
4. **Diseño ≠ Producto** — Los conceptos visuales (Stitch) son propuestas, no entregables finales
5. **Calidad sobre cantidad** — 10 leads bien cualificados valen más que 1000 genéricos
6. **Respeta normativa** — GDPR, CAN-SPAM, LSSI según tu jurisdicción

---

## 🔄 Flujo de Trabajo Típico (Ambos Equipos)

```mermaid
graph LR
    A[Agente Prospección<br/>Raúl / Dalia] -->|Leads cualificados + investigación| B[Agente Análisis/Estrategia<br/>Canel / Vilma]
    B -->|Propuesta personalizada<br/>(+ diseño Stitch en Upso)| C{Revisión<br/>Humana}
    C -->|Aprobado| D[Agente Coordinador/Outreach<br/>Fidel / Machi]
    D -->|Gestión Gmail<br/>Seguimiento<br/>Cierre| E[Cliente 🎉]
    C -->|Rechazado/Modificar| B
```

---

## 💡 Ideas para Extender

- **Añadir agente de Onboarding** — Para activación post-venta
- **Integrar CRM** — Notion, Airtable, HubSpot via webhooks
- **Métricas automáticas** — Dashboard de tasas de respuesta, conversión, ciclo de venta
- **A/B testing de prompts** — Versiones paralelas de Canel/Vilma con enfoques distintos
- **Agente de Competencia** — Monitoriza cambios en web de competidores

---

## 📄 Licencia

Uso libre para adaptar a tus propios proyectos. Si lo usas como base para un producto comercial, se agradece mención.

---

## 🤝 Créditos

Desarrollado y usado en producción por **David** para:
- **[Kruvx](https://kruvx.com)** — Marketing de referidos simple para PYMES
- **[Upso](https://upso.es)** — Desarrollo web, apps y software a medida

Construidos sobre **Hermes** — Framework de agentes de IA.

---

> **¿Tienes dudas para adaptar los bots a tu caso?** Abre un issue o revisa los archivos `*_sould.md` como referencia: cada sección está comentada para que sepas qué cambiar y por qué.