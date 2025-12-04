A continuación tienes un `prd.md` listo para usar en un flujo de vibe coding para una webapp de sitios para odontólogos en México, especificando el uso de Astro y “astro blocks” (secciones construidas como bloques reutilizables de UI).[1][2][3]

***

# PRD – Webapp de sitios para odontólogos (México) usando Astro Blocks

## 1. Propósito

Crear una plantilla de sitio web para consultorios odontológicos en México, pensada para odontólogos con presupuesto medio que aún no cuentan con presencia web profesional.  
El objetivo principal es ayudar al odontólogo a:  
- Ganar confianza inmediata con pacientes nuevos.[4][5]
- Facilitar el agendado de citas (WhatsApp y/o formulario).[6][4]
- Explicar servicios y precios de manera simple, en español neutro enfocado al mercado mexicano.[5][7]

El proyecto debe estar construido en Astro, con **bloques/secciones reutilizables (“astro blocks”)** que puedan combinarse y reordenarse fácilmente entre distintos consultorios.[2][3][1]

## 2. Alcance

La primera versión (MVP) debe generar un sitio estático para un consultorio individual o pequeña clínica, con las siguientes secciones:

1. Inicio (Home)  
2. Servicios  
3. El Doctor / El Equipo  
4. Testimonios / Casos  
5. Agenda tu cita  
6. Contacto + mapa  
7. Aviso de privacidad  

Todas estas secciones deben implementarse como **bloques Astro reutilizables** (por ejemplo: `HeroDentist.astro`, `ServicesGrid.astro`, etc.), de modo que puedan reusarse para otros odontólogos cambiando solo props o contenido.[8][1][2]

No se incluye en el MVP:  
- Blog o sección de artículos.  
- Portal de pacientes con login.  
- Integraciones complejas con software de gestión clínica (solo enlaces externos o integración ligera si es muy simple).[9][5]

## 3. Usuarios objetivo

- Odontólogos independientes o pequeñas clínicas en México, con 1–3 consultorios.[10][11]
- Suelen usar WhatsApp y redes, pero no tienen sitio o tienen uno muy básico.  
- Les importa:  
  - Verse profesionales y confiables.[12][4]
  - Que el paciente pueda agendar rápido sin llamar.[4][6]
  - Que el sitio se vea bien en móvil.[8][5]

Pacientes finales (usuarios del sitio):  
- Personas en México que buscan dentista en su colonia/ciudad.[13][4]
- Muchos llegan desde Google Maps, Google Search o recomendaciones en redes.[5][9]

## 4. Arquitectura de información

### Secciones y contenido mínimo

**1. Inicio (Home)**  
Objetivo: generar confianza en menos de 5 segundos y empujar a “Agenda tu cita”.[14][4]
Contenido mínimo:  
- Hero con: foto del odontólogo/consultorio, claim corto, botón principal “Agenda tu cita”.[4][5]
- Resumen de 3–4 servicios clave.[7][14]
- Destacado de beneficios: atención cercana, ubicación, facilidades de pago, etc.[12][4]

**2. Servicios**  
Objetivo: explicar tratamientos de forma simple y orientada a problemas del paciente.[7][5]
Contenido:  
- Lista de servicios agrupados: odontología general, ortodoncia, odontopediatría, estética, urgencias.[7][12]
- Para servicios importantes: breve explicación, beneficios, indicaciones típicas.[15][5]

**3. El Doctor / El Equipo**  
Objetivo: mostrar credenciales y humanizar al profesional.[5][12]
Contenido:  
- Foto del odontólogo.  
- Nombre completo, cédula profesional, especialidad.[12][5]
- Formación relevante y 2–3 aspectos de experiencia.[15][5]

**4. Testimonios / Casos**  
Objetivo: prueba social para bajar la ansiedad de precio y tratamientos.[14][4]
Contenido:  
- 3–6 testimonios con nombre de pila + inicial + colonia.[9]
- Opcional: 2–3 casos de estética/ortodoncia con consentimiento, si el cliente los proporciona.[7][12]

**5. Agenda tu cita**  
Objetivo: conversión a contacto/cita.[6][4]
Contenido:  
- Botón de WhatsApp con mensaje predefinido.[6][4]
- Formulario simple (nombre, teléfono, motivo de consulta, preferencia de horario).[5][6]

**6. Contacto + mapa**  
Objetivo: que el paciente pueda llegar al consultorio sin fricción.[6][5]
Contenido:  
- Dirección completa, colonia, ciudad, referencias.[5]
- Teléfono, WhatsApp, correo, horarios.[10][5]
- Mapa embebido de Google Maps.[6][5]

**7. Aviso de privacidad**  
Objetivo: cumplimiento básico y confianza en el manejo de datos.[15][5]
Contenido:  
- Texto genérico parametrizable por consultorio (no redactarlo aquí, solo soportar la sección).  
- Referencia a manejo de datos personales de salud del formulario.[15][5]

## 5. Diseño basado en Astro Blocks

### Requisitos técnicos

- Framework: Astro.[8]
- Modelo de UI: **componentes y bloques reutilizables** (“astro blocks”).[3][1][2]
- Cada sección clave debe ser un bloque independiente, configurable vía props o data (por ejemplo, objetos JSON / frontmatter).[1][2]

Ejemplo de bloques requeridos (nombres de referencia):

- `HeroDentist.astro` – hero con título, subtítulo, CTA principal y foto.[2][1]
- `ServicesGrid.astro` – grid de servicios con icono, nombre y descripción.[2][8]
- `DoctorProfile.astro` – bloque con foto, nombre, cédula, descripción corta.[2]
- `TestimonialsList.astro` – lista de testimonios con nombre y colonia.[2]
- `AppointmentCTA.astro` – bloque con botón de WhatsApp y/o link a formulario.[16][1]
- `ContactInfo.astro` – bloque de datos de contacto.  
- `MapEmbed.astro` – bloque para renderizar Google Maps con URL configurable.[5][6]
- `PrivacyNotice.astro` – bloque de texto legal.  

Los bloques deben poder combinarse para generar variantes de página (por ejemplo, home con o sin testimonios, home con servicios destacados, etc.).[3][2]

### Guías de diseño

- Diseño mobile-first, responsive.[8][5]
- Estilo visual neutro y limpio, fácil de adaptar a branding de cada odontólogo (colores principales, logo, tipografía base).[8]
- Enfoque en performance: HTML estático, sin JS innecesario; JS solo donde sea imprescindible (por ejemplo, mapa o algún componente interactivo).[17][8]

## 6. Flujo de usuario (paciente)

Camino principal esperado:

1. Llega al Home (desde Google Search o Maps).[4][5]
2. Ve hero, identifica ciudad/colonia, ve CTA “Agenda tu cita”.[14][4]
3. Scrollea para ver servicios y foto del doctor.[7][5]
4. Revisa 1–3 testimonios.[14][4]
5. Hace clic en “Agenda tu cita” →  
   - Abre WhatsApp con mensaje predefinido, o  
   - Completa formulario y recibe mensaje de confirmación en pantalla.[4][6]

Flujo alterno:

- Va directo a sección Contacto.  
- Abre Google Maps para ver la ruta.[6][5]

## 7. Requerimientos funcionales

1. El contenido del sitio debe poder configurarse desde archivos (por ejemplo, JSON, YAML, MD/MDX, o collections de contenido de Astro) para cada odontólogo sin tocar el código de los bloques.[18][2]
2. Posibilidad de crear múltiples instancias de sitio (uno por odontólogo) reutilizando los mismos bloques.[18][3]
3. El botón de WhatsApp debe aceptar: número en formato internacional y texto de mensaje parametrizable.[4][6]
4. El formulario de contacto/agenda debe:  
   - Validar campos requeridos.  
   - Mostrar mensaje de éxito o error.  
   - En MVP, puede enviar correo (si se integra) o simular envío mientras se define infraestructura.[5]

## 8. Requerimientos no funcionales

- Performance: seguir buenas prácticas de Astro, priorizando HTML estático y carga mínima de JS.[17][8]
- Accesibilidad básica (contrastes, etiquetas de formulario, alt en imágenes).[2]
- SEO on-page básico:  
  - Títulos y meta descripciones personalizables por sitio.  
  - Schema básico para negocio local (si se decide en una iteración posterior).[8][5]

## 9. Éxito y métricas (para producto)

- El odontólogo entiende el valor del sitio en una demo de menos de 5 minutos.[9]
- Desde móvil, un paciente puede llegar a mandar un mensaje de WhatsApp o enviar el formulario en menos de 3 clics.[4][6]
- Tiempo para levantar un nuevo sitio (cambiando solo contenido y branding) ≤ 1 día hábil usando los mismos astro blocks.[18][3]

## 10. Notas para implementación en vibe coding

Cuando se trabaje con un asistente en modo vibe coding, usar prompts del tipo:

- “Genera la estructura de archivos Astro para estos bloques…”.  
- “Genera el código de `HeroDentist.astro` con props para título, subtítulo, CTA y foto…”.  
- “Crea una página `index.astro` que use los astro blocks definidos y simule el contenido de un consultorio en CDMX…”.  

La prioridad es que el código resultante use **bloques de UI reutilizables en Astro** para poder iterar rápido en diseño y contenido sin reescribir layouts.[16][1][2]
