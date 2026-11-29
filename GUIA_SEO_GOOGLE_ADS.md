# SEO local y Google Ads — Medical Marc

## Objetivo comercial

Atraer solicitudes reales de:
1. Ambulancias particulares y traslados hospitalarios en Ciudad de México.
2. Traslados entre CDMX y municipios del Estado de México.
3. Traslados foráneos en ambulancia con origen en CDMX.
4. Cobertura médica para eventos públicos y privados.

La conversión principal del sitio es una llamada directa o una solicitud de cotización por WhatsApp. El visitante elige uno de los dos números y debe pulsar Enviar en WhatsApp.

## Páginas y grupos de búsqueda

| Página | Intención de búsqueda | Términos que conviene trabajar |
|---|---|---|
| `index.html` | Servicio general | ambulancias particulares, ambulancia privada, Medical Marc |
| `ambulancias-particulares-cdmx.html` | Servicio local CDMX | ambulancias particulares CDMX, ambulancia privada CDMX, ambulancia para traslado hospitalario CDMX |
| `ambulancias-estado-de-mexico.html` | Servicio local Edomex | ambulancias particulares Estado de México, ambulancia privada Naucalpan, ambulancia Tlalnepantla |
| `traslados-foraneos-desde-cdmx.html` | Traslado de larga distancia | traslado foráneo en ambulancia desde CDMX, ambulancia para traslado a otro estado |
| `traslados-hospitalarios.html` | Traslado hospitalario | traslado de hospital a domicilio en ambulancia, ambulancia para alta hospitalaria |
| `cobertura-medica-eventos.html` | Evento | cobertura médica para eventos CDMX, ambulancia para eventos, servicio prehospitalario para eventos |

Las frases son objetivos de contenido, no volúmenes de búsqueda ni promesas de tráfico.

## SEO local: hospitales y zonas

El sitio incluye contenido para que una persona pueda solicitar una cotización desde o hacia zonas hospitalarias y médicas de CDMX, y desde o hacia municipios del Estado de México como Naucalpan, Tlalnepantla, Huixquilucan, Atizapán, Cuautitlán Izcalli y Ecatepec.

**Antes de anunciar estas ubicaciones, confirma que Medical Marc puede atender realmente cada ruta.** El texto actual las presenta como referencias para cotizar y aclara que la atención está sujeta a revisión de ruta y disponibilidad. No crees páginas por cada hospital o municipio con contenido repetido; crea una página local solo si puedes aportar información específica, útil y verdadera para ese lugar.

No se afirma que Medical Marc tenga convenios, bases, presencia permanente ni afiliación con hospitales. No publiques nombres de hospitales como socios sin autorización.

## Google Business Profile

1. Reclama o crea el Perfil de Negocio de Google.
2. Usa el nombre comercial real y el mismo teléfono que aparece en el sitio.
3. Si Medical Marc opera como negocio de área de servicio y no recibe público en una dirección comercial, sigue las reglas de Google para ocultar la dirección residencial o privada y definir solo áreas realmente atendidas.
4. Añade categorías que describan la actividad real; no elijas categorías solo por volumen de búsqueda.
5. Completa horarios reales, teléfono, dominio, descripción y servicios.
6. Sube fotografías reales y autorizadas de unidades, equipo, personal y servicios.
7. Solicita reseñas auténticas a clientes reales, sin comprarlas ni ofrecer incentivos indebidos.
8. Responde reseñas y preguntas con información veraz.

## Google Search Console

1. Verifica el dominio `ambulanciasmedicalmarc.lat`.
2. Envía `https://ambulanciasmedicalmarc.lat/sitemap.xml`.
3. Inspecciona las URLs principales y solicita indexación.
4. Revisa páginas indexadas, consultas, impresiones, clics y CTR.
5. Cada mes identifica consultas con impresiones y posición baja y mejora el contenido que realmente responde a esa búsqueda.

## Google Ads: estructura recomendada

### Campaña 1 — Ambulancias particulares CDMX
- Grupo: ambulancia privada / ambulancia particular.
- Página final: `ambulancias-particulares-cdmx.html`.
- CTA: llamada y WhatsApp.
- Ubicación: CDMX y solo zonas operativas confirmadas.

### Campaña 2 — Traslados hospitalarios
- Grupo: traslado hospital a domicilio / alta hospitalaria / traslado entre hospitales.
- Página final: `traslados-hospitalarios.html`.
- CTA: formulario de ruta y WhatsApp.

### Campaña 3 — Estado de México
- Grupo: ambulancia particular Edomex / Naucalpan / Tlalnepantla.
- Página final: `ambulancias-estado-de-mexico.html`.
- Ubicación: municipios que Medical Marc pueda atender realmente.

### Campaña 4 — Traslados foráneos
- Grupo: traslado en ambulancia desde CDMX a otro estado.
- Página final: `traslados-foraneos-desde-cdmx.html`.
- CTA: cotización de origen y destino.

### Campaña 5 — Cobertura médica de eventos
- Grupo: ambulancia para evento / cobertura prehospitalaria.
- Página final: `cobertura-medica-eventos.html`.
- CTA: cotización con fecha, sede, horario y aforo.

### Segmentación y términos negativos
- Usa la opción de ubicación basada en presencia física de las personas en las áreas objetivo cuando el servicio sea estrictamente local.
- Ajusta horarios de anuncios a los horarios reales de atención telefónica.
- Revisa términos de búsqueda semanalmente.
- Evalúa como negativas, si no son relevantes para Medical Marc: empleo, vacantes, sueldo, curso gratis, ambulancia de juguete, maqueta, dibujo, sirena mp3, descargar.
- No bloquees automáticamente términos como “urgencia”, “hospital”, “traslado” o “foráneo” sin revisar su intención comercial.

## Medición

En `assets/js/config.js` configura únicamente valores reales:

```js
googleAdsId: "AW-ID-REAL",
googleAdsConversions: {
  call: "AW-ID-REAL/ETIQUETA_LLAMADA",
  whatsapp: "AW-ID-REAL/ETIQUETA_WHATSAPP",
  quote: "AW-ID-REAL/ETIQUETA_COTIZACION"
}
```

El tag se carga solo después de que el visitante acepta la medición. Las acciones que puede medir el sitio son clic de llamada, clic de WhatsApp y apertura de WhatsApp desde el formulario.

Un clic no demuestra que la llamada fue contestada, que el mensaje fue enviado ni que se contrató un traslado. Para optimizar por cotizaciones calificadas, lleva un registro comercial/CRM y, cuando sea posible, importa conversiones offline con los consentimientos aplicables.

## Rendimiento y experiencia móvil

El diseño usa una sola versión responsive para escritorio y móvil, con contenido principal visible en HTML, imágenes WebP, tamaños reservados, botones grandes y barra inferior de contacto.

Google recomienda que el contenido, metadatos, imágenes y datos estructurados estén disponibles también para el rastreo móvil. Revisa los Core Web Vitals en Search Console y PageSpeed Insights. Los objetivos recomendados por Google para una buena experiencia son:
- LCP: menos de 2.5 segundos.
- INP: menos de 200 milisegundos.
- CLS: menos de 0.1.

No es suficiente lograr una puntuación técnica: revisa el sitio en teléfonos Android e iPhone reales, con conexión móvil y teclado abierto.

## Buenas prácticas y límites

- No inventar tarifas, certificaciones, número de ambulancias, personal, tiempos de llegada, direcciones ni convenios.
- No usar reseñas falsas ni datos estructurados de reseñas no verificadas.
- No crear páginas de ciudades repetidas solo para posicionar.
- No prometer atención 24/7 si no está confirmada operativamente.
- Mantener actualizado el aviso de privacidad y el Perfil de Negocio.
- El posicionamiento orgánico y la indexación dependen de Google; no se puede garantizar el primer lugar.

## Fuentes oficiales

- Google Search Central — Mobile-first indexing: https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing
- Google Search Central — Page experience: https://developers.google.com/search/docs/appearance/page-experience
- Google Search Central — Core Web Vitals: https://developers.google.com/search/docs/appearance/core-web-vitals
- Google Search Central — LocalBusiness structured data: https://developers.google.com/search/docs/appearance/structured-data/local-business
- Google Search Central — SEO Starter Guide: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
- Google Business Profile — Guidelines: https://support.google.com/business/answer/3038177
