# Plan de Desarrollo - AI Brief Generator MVP

**Resumen:** Desarrollar un generador de briefs estructurados y tickets para Jira/Linear usando IA, con soporte para input multimodal (texto, imágenes, PDFs) y editor inteligente, entregable como aplicación web full-stack.

---

## 1. Tech Stack Recomendado

### Frontend
- **Framework:** Next.js 14+ (App Router) con TypeScript
- **Estilos:** TailwindCSS + shadcn/ui
- **Editor:** TipTap o Lexical para editor estructurado
- **Upload:** react-dropzone para adjuntos

### Backend
- **Runtime:** Node.js con Next.js API Routes / Edge Functions
- **AI/LLM:** OpenAI GPT-4o / Claude 3.5 Sonnet via API
- **Vector DB:** Pinecone o Supabase pgvector (para contexto histórico futuro)
- **File Storage:** AWS S3 / Cloudflare R2 para adjuntos

### Base de Datos
- **Primaria:** PostgreSQL (via Supabase o Railway)
- **Schema:** Briefs, Tickets, Versiones, Adjuntos

### Infraestructura
- **Hosting:** Vercel (frontend + serverless functions)
- **Autenticación:** Clerk o NextAuth.js
- **Monitoreo:** Vercel Analytics + LogSnag

---

## 2. Arquitectura de Datos (Schema)

```
Brief {
  id: UUID
  user_id: UUID
  status: draft | generated | finalized
  input_text: TEXT
  input_attachments: JSON[]
  generated_content: JSON  // Estructura del brief
  ticket_data: JSON        // Estructura del ticket
  version: INTEGER
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}

Attachment {
  id: UUID
  brief_id: UUID
  type: image | pdf | link
  url: STRING
  metadata: JSON  // Extraído por OCR/AI
  created_at: TIMESTAMP
}

Version {
  id: UUID
  brief_id: UUID
  version_number: INTEGER
  content: JSON
  created_at: TIMESTAMP
}
```

---

## 3. Componentes del Sistema

### 3.1 Input Layer
- **TextInput:** Área de texto libre con límite de tokens
- **AttachmentUploader:** Drag & drop para imágenes/PDFs
- **LinkInput:** URLs a Jira/Confluence/Notion
- **SubmitButton:** Trigger de generación

### 3.2 AI Processing Layer
- **RequestClassifier:** Determina tipo de feature y template
- **AttachmentProcessor:** 
  - OCR para imágenes (Tesseract o API)
  - Extracción de texto de PDFs
  - Análisis de contenido visual
- **BriefGenerator:** 
  - Prompt engineering para generar estructura
  - Chain-of-thought para user stories y ACs
- **Validator:** Linting de calidad (campos obligatorios)

### 3.3 Editor & Refinement Layer
- **StructuredEditor:** Edición por campos (Contexto, Problema, Objetivo, etc.)
- **SuggestionOverlay:** Sugerencias inline de IA
- **VersionHistory:** Lista de versiones guardadas
- **LockToggle:** Marcar secciones como "IA-editable" o "protegido"

### 3.4 Export Layer
- **BriefExporter:** Markdown / JSON / Copy-to-clipboard
- **TicketExporter:** Formato Jira / Linear (JSON para copy-paste)
- **ShareLink:** URL pública o privada para colaboración

---

## 4. Roadmap de Implementación (4-6 semanas)

### Semana 1: Setup y Foundation
- [ ] Inicializar proyecto Next.js + TypeScript + Tailwind
- [ ] Configurar shadcn/ui componentes base
- [ ] Setup base de datos (Supabase PostgreSQL)
- [ ] Configurar autenticación (Clerk)
- [ ] Crear schema de DB y migrations
- [ ] Setup OpenAI API y rate limiting

### Semana 2: Input y AI Core
- [ ] Implementar TextInput con límite de caracteres
- [ ] Implementar AttachmentUploader (S3/R2 integration)
- [ ] Implementar AttachmentProcessor (OCR + text extraction)
- [ ] Crear prompts para RequestClassifier
- [ ] Crear prompts para BriefGenerator
- [ ] API endpoint: `/api/generate-brief`
- [ ] Testing de calidad de generación

### Semana 3: Editor y Versionado
- [ ] Implementar StructuredEditor (campos del brief)
- [ ] Integrar editor de texto enriquecido (TipTap)
- [ ] Implementar VersionHistory component
- [ ] API endpoints: `/api/briefs/[id]/versions`
- [ ] Sistema de sugerencias inline (básico)
- [ ] Autosave de drafts

### Semana 4: Export y Polish
- [ ] Implementar BriefExporter (Markdown/JSON)
- [ ] Implementar TicketExporter (Jira/Linear format)
- [ ] UI polish y responsive design
- [ ] Error handling y estados de carga
- [ ] Testing E2E de flujo completo
- [ ] Optimización de prompts

### Semana 5-6: Refinamiento y Features Adicionales
- [ ] Mejorar detección de inconsistencias (texto vs adjuntos)
- [ ] Implementar sugerencias context-aware básicas
- [ ] Feedback loop (thumbs up/down en ACs generados)
- [ ] Onboarding UI y empty states
- [ ] Performance optimization
- [ ] Bug fixes y edge cases

---

## 5. Estructura del Proyecto

```
app/
├── (auth)/
│   └── login/
├── api/
│   ├── auth/
│   ├── briefs/
│   │   ├── [id]/
│   │   │   ├── generate/route.ts
│   │   │   ├── versions/route.ts
│   │   │   └── export/route.ts
│   │   └── route.ts
│   └── upload/route.ts
├── briefs/
│   ├── [id]/
│   │   ├── page.tsx           // Editor de brief
│   │   └── layout.tsx
│   └── new/
│       └── page.tsx           // Input inicial
├── components/
│   ├── brief/
│   │   ├── BriefEditor.tsx
│   │   ├── BriefPreview.tsx
│   │   ├── StructuredField.tsx
│   │   └── VersionHistory.tsx
│   ├── input/
│   │   ├── TextInput.tsx
│   │   ├── AttachmentUploader.tsx
│   │   └── LinkInput.tsx
│   ├── export/
│   │   ├── BriefExporter.tsx
│   │   └── TicketExporter.tsx
│   └── ui/                    // shadcn components
├── lib/
│   ├── ai/
│   │   ├── prompts/
│   │   │   ├── classifier.ts
│   │   │   └── generator.ts
│   │   ├── attachmentProcessor.ts
│   │   └── validator.ts
│   ├── db/
│   │   ├── schema.ts
│   │   └── queries.ts
│   ├── export/
│   │   ├── markdown.ts
│   │   ├── jira.ts
│   │   └── linear.ts
│   └── types/
│       └── index.ts
└── hooks/
    ├── useBrief.ts
    ├── useVersions.ts
    └── export.ts
```

---

## 6. Prompts de IA Clave

### 6.1 Request Classifier
```
Analiza el siguiente input de un product manager y clasifica:
1. Tipo de feature: [UX_ITERATION | BUG_FIX | EXPERIMENT | ONBOARDING | REPORT | INTEGRATION | OTHER]
2. Nivel de madurez: [IDEA_INITIAL | SPEC_PARTIAL | SPEC_COMPLETE]
3. Stakeholder primario: [PRODUCT | MARKETING | SALES | CS | LEGAL]

Input: {{user_input}}

Responde en JSON estricto.
```

### 6.2 Brief Generator
```
Eres un Product Manager experto en B2B SaaS. Genera un brief estructurado a partir del input del usuario.

Input: {{user_input}}
Contexto enriquecido: {{enriched_context}}
Tipo de feature: {{feature_type}}

Genera un brief con estos campos obligatorios:
- Contexto: descripción del entorno
- Problema: problema a resolver con evidencia
- Objetivo: meta SMART con KPI primario
- Alcance: in_scope y out_of_scope
- Requerimientos funcionales: lista numerada
- Requerimientos no funcionales: performance, seguridad, etc.
- User stories: formato "Como [rol], quiero [acción] para [beneficio]"
- Acceptance criteria: criterios específicos y verificables
- KPIs: métricas primarias y secundarias

Responde en JSON estricto siguiendo el schema del brief.
```

---

## 7. Criterios de Éxito (MVP)

- [ ] Generación de brief estructurado en < 30 segundos
- [ ] Precisión de user stories y ACs > 80% (basado en feedback de PMs)
- [ ] Soporte para adjuntos: imágenes (mockups) y PDFs
- [ ] Exportación funcional a Jira y Linear (formato copy-paste)
- [ ] Editor que permite editar y regenerar secciones específicas
- [ ] Versionado básico funcional (guardar múltiples versiones)
- [ ] UI/UX intuitiva para PMs no técnicos

---

## 8. Riesgos y Mitigaciones

| Riesgo | Mitigación |
|--------|------------|
| Calidad variable de generación de IA | Prompt engineering iterativo + feedback loop |
| Costos de API (OpenAI) | Rate limiting + caching de resultados comunes |
| Complejidad de procesamiento de adjuntos | MVP: solo OCR básico, iterar con modelos multimodales |
| Adopción por equipos de ingeniería | Posicionar como "asistente" no "reemplazo", incluir paso de revisión técnica |

---

## 9. Próximos Pasos Inmediatos

1. **Setup del proyecto:** Inicializar Next.js con el stack seleccionado
2. **Diseño UI/UX:** Crear wireframes de las 3 pantallas principales (Input, Editor, Export)
3. **Prueba de concepto:** Implementar un endpoint simple de generación con GPT-4
4. **Schema de DB:** Definir e implementar migraciones iniciales

---

*Plan generado para: AI Brief Generator MVP*
*Basado en: brief-requirements.md*
