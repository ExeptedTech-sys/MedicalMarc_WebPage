# Auditoría técnica — Medical Marc

**Fecha:** 29 de noviembre de 2026  
**Paquete:** Medical Marc · GitHub Pages · revisión con logo oficial y Enfermeras Cuidadoras  
**Dominio configurado:** `ambulanciasmedicalmarc.lat`

## Resultado general

La versión anterior se sometió a revisión estática y pruebas de interacción en Chromium mediante un documento local simulado. Los resultados de esa build se conservan como historial y no se presentan como certificación de la actualización del 29-11-2026.

## Comprobaciones realizadas

| Área | Resultado |
|---|---|
| Páginas HTML | 8 páginas revisadas; cada una tiene un H1 |
| IDs HTML | Sin IDs duplicados |
| Enlaces locales y anclas | Sin rutas ni destinos internos rotos |
| Imágenes | 12 recursos válidos; nuevo cartel de Enfermeras Cuidadoras incluido |
| Texto alternativo | Todas las imágenes tienen `alt` |
| CSS | 407 reglas analizadas; 0 errores de sintaxis |
| JavaScript | `app.js`, `config.js` y `sw.js`: `node --check` correcto |
| JSON-LD | Todos los bloques JSON-LD se pueden analizar |
| Sitemap | 7 URLs; todas corresponden a archivos existentes |
| Manifest PWA | JSON válido |
| GitHub Pages | Preparado para publicar desde `main` y `/ (root)` |
| Dominio | `CNAME` contiene `ambulanciasmedicalmarc.lat` |
| ExeptedTech | Logo recuperado del archivo original de SIAMA; enlace a `https://exeptedtech.xyz` |

## Pruebas dinámicas de la versión anterior (28-11-2026)

- Menú móvil: abre, actualiza `aria-expanded` y se cierra al seleccionar un enlace.
- Llamadas: los botones apuntan a `tel:+525652187978`.
- WhatsApp: el selector abre y prepara enlaces para `525652187978` y `525516941187`.
- Formulario: rechaza teléfonos inválidos, exige los campos obligatorios y prepara un mensaje con origen, destino, servicio y contacto.
- Asistente MARC: responde preguntas de traslado foráneo y dirige casos que parecen emergencia vital al 911.
- Galería: abre la vista ampliada y se cierra con Escape.
- Menú flotante: muestra la acción de llamada directa y el acceso al selector de WhatsApp.
- Ancho móvil: no se detectó desbordamiento horizontal en 320, 360, 375, 390, 412 y 430 px.
- Escritorio: no se detectó desbordamiento horizontal a 1440 px.
- Errores de ejecución JavaScript detectados durante estas pruebas: 0.

## Funciones incluidas

- Diseño responsive mobile-first para Android e iOS.
- Diseño de escritorio.
- Menú con iconos por sección.
- Barra de contacto fija en móvil.
- Botón flotante de contacto con animación pulsante.
- Llamada directa al número indicado.
- Selector entre dos números de WhatsApp y mensaje prellenado.
- Formulario de cotización y geolocalización opcional con permiso expreso.
- Asistente local de preguntas frecuentes.
- Galería ampliable de las imágenes entregadas.
- Consentimiento para medición de Google Ads, activado solo si se configura un ID real.
- Captura de UTM / gclid para atribución de campaña.
- PWA básica y service worker.
- Páginas SEO independientes para CDMX, Estado de México, traslados foráneos, traslados hospitalarios y eventos.
- Sitemap, robots, canonical, Open Graph y datos estructurados.

## Pendientes antes de producción

1. **Aviso de privacidad:** hay cinco campos entre corchetes que requieren razón social/nombre legal, domicilio, correo de privacidad, procedimiento ARCO y fecha. No se inventaron.
2. **Cobertura:** confirma que Medical Marc puede atender los municipios y corredores mencionados. El contenido los presenta como rutas para cotizar y no garantiza atención inmediata.
3. **Disponibilidad:** el cartel proporcionado de atención prehospitalaria contiene la frase “Disponibles siempre” / “24/7”. Confirma que esa promesa corresponde a la operación real antes de publicar o reemplaza el cartel.
4. **Google Ads:** `googleAdsId` y etiquetas de conversión están vacíos hasta que se proporcionen los identificadores reales.
5. **Dominio:** no se pudo confirmar desde esta auditoría que DNS, certificado HTTPS o el sitio público estén activos. Eso se verifica después de configurar GoDaddy y publicar en GitHub.
6. **Dispositivos reales:** las pruebas son simulaciones de viewport en Chromium. Después de publicar, revisa el sitio en Android y iPhone físicos, especialmente permisos de ubicación, apertura de WhatsApp y llamada telefónica.

## Alcance de los mensajes

El formulario no almacena solicitudes en un servidor. Prepara un mensaje de WhatsApp y el visitante debe elegir el número y pulsar **Enviar**. Un clic de llamada o WhatsApp no demuestra que se haya contestado ni que se haya contratado el servicio.

La auditoría no garantiza ausencia absoluta de errores en todos los navegadores, redes o dispositivos; sí documenta las pruebas realizadas sobre los archivos entregados.


## Revisión de actualización visual — 29 de noviembre de 2026

- Logotipo oficial recibido en `medical marc.jpg`, adaptado a un lockup horizontal para encabezados y pies de página.
- Icono de marca, favicon, icono PWA, Apple Touch Icon y Open Graph actualizados.
- Cartel de Enfermeras Cuidadoras optimizado a WebP e integrado en la sección de servicios, galería y formulario.
- Formulario y FAQ actualizados con la opción Enfermeras Cuidadoras.
- Se agregaron animaciones progresivas con IntersectionObserver y soporte de movimiento reducido.
- Service worker actualizado a `medical-marc-shell-v3` para invalidar caché anterior.
- El despliegue desde la rama `main` y la propagación DNS todavía requieren publicación en GitHub y configuración en GoDaddy.


## Alcance de las pruebas de esta revisión (29-11-2026)

La actualización se volvió a comprobar mediante análisis estático: sintaxis JavaScript, parseo CSS, referencias de recursos, IDs HTML, imágenes con texto alternativo, JSON-LD, manifiesto PWA, rutas internas, dominio y estructura del ZIP. Las comprobaciones estáticas terminaron sin errores detectados.

El navegador Chromium del entorno de construcción bloqueó la navegación local por una política de administración, por lo que no fue posible repetir aquí la prueba de interacciones en navegador para esta revisión. Las pruebas dinámicas del paquete anterior no deben considerarse una certificación de esta nueva versión. Después de subirla, revisa en Android y iPhone el menú, los botones de llamada, el selector de WhatsApp, el formulario, la galería y el botón flotante.
