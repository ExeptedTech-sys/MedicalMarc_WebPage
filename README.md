# Medical Marc — sitio web optimizado para GitHub Pages

Sitio estático en español para Medical Marc. Diseñado con prioridad móvil (Android/iOS), contacto directo, cotización por WhatsApp y páginas SEO para CDMX, Estado de México y traslados foráneos con origen en CDMX.

**Dominio configurado en el proyecto:** `ambulanciasmedicalmarc.lat`

## 1. Qué incluye esta versión

- Rediseño visual completo con identidad azul marino, cian, rojo y blanco de Medical Marc.
- Diseño responsive mobile-first con menú móvil, botones grandes, barra inferior de contacto y safe areas para iPhone.
- Fotografía principal de la ambulancia Medical Marc y los tres carteles de campaña que proporcionó el cliente.
- Se eliminaron las fotografías genéricas de la versión anterior. El directorio `assets/img/` contiene el logotipo oficial actualizado, fotografías y carteles de Medical Marc, además del distintivo ExeptedTech reutilizado del ZIP original de SIAMA.
- Botón flotante animado de contacto con dos acciones: llamada directa y selector de WhatsApp.
- Llamada directa al `56 5218 7978` mediante `tel:+525652187978`.
- Selector de WhatsApp con:
  - `56 5218 7978` → `https://wa.me/525652187978`
  - `55 1694 1187` → `https://wa.me/525516941187`
- Mensajes de WhatsApp prellenados para CTA y formularios. El usuario debe revisar y pulsar **Enviar** dentro de WhatsApp; el sitio no envía mensajes por su cuenta.
- Formulario de cotización con servicio, teléfono, origen, destino, fecha, horario, movilidad y detalles logísticos.
- Botón opcional para insertar la ubicación aproximada en el origen, solo después de que el visitante pulse el botón y autorice al navegador.
- Galería de las nuevas imágenes con vista ampliada (lightbox), incluido el cartel de Enfermeras Cuidadoras.
- Servicio de Enfermeras Cuidadoras añadido a las tarjetas de servicio, formulario, FAQ y asistente MARC.
- Asistente local de orientación MARC. Responde preguntas frecuentes mediante reglas locales; no usa una API de IA, no diagnostica y no consulta disponibilidad en tiempo real.
- Captura de parámetros UTM / gclid para atribución de campañas durante la sesión.
- Preparación para Google Ads con consentimiento. No hay IDs de Google Ads inventados ni etiquetas activas.
- PWA básica: manifiesto, iconos y caché de recursos principales para instalación en dispositivos compatibles.
- Distintivo flotante de ExeptedTech que enlaza a `https://exeptedtech.xyz`.
- SEO técnico: títulos, descripciones, canonical, Open Graph, JSON-LD, robots.txt, sitemap y páginas de servicio independientes.
- Páginas específicas:
  - `ambulancias-particulares-cdmx.html`
  - `ambulancias-estado-de-mexico.html`
  - `traslados-foraneos-desde-cdmx.html`
  - `traslados-hospitalarios.html`
  - `cobertura-medica-eventos.html`

## 2. Contactos configurados

El número de llamadas es fijo y abre directamente la aplicación de teléfono:

- **Llamadas:** 56 5218 7978 (`+52 56 5218 7978`)

El botón de WhatsApp permite elegir:

- **WhatsApp 1:** 56 5218 7978
- **WhatsApp 2:** 55 1694 1187

Los números están centralizados en `assets/js/config.js`. Si cambian, edita ese archivo y conserva el formato internacional sin signos en los números de WhatsApp.

## 3. Publicar en GitHub Pages

1. Crea un repositorio llamado `medical-marc` en tu cuenta de GitHub.
2. Descomprime el ZIP.
3. Copia **todo el contenido que está dentro del ZIP** directamente a la raíz del repositorio. No subas una carpeta contenedora extra.
4. Comprueba que `index.html`, `CNAME`, `robots.txt`, `sitemap.xml`, `sw.js`, `manifest.webmanifest` y la carpeta `assets` estén en la raíz.
5. Haz commit en la rama `main`.
6. En GitHub abre **Settings → Pages**.
7. En **Build and deployment**, selecciona **Deploy from a branch**. En Branch selecciona `main` y `/ (root)`, y pulsa **Save**.
8. Espera a que GitHub Pages publique el sitio. En Settings → Pages aparecerá el enlace temporal `github.io`.
9. En **Settings → Pages → Custom domain**, escribe `ambulanciasmedicalmarc.lat` si no aparece automáticamente.
10. Configura GoDaddy siguiendo `CONFIGURAR-DOMINIO-GODADDY.md`.
11. Cuando GitHub valide DNS y emita el certificado, activa **Enforce HTTPS**.

### Subir desde Android

Consulta `SUBIR-DESDE-ANDROID.md`. En este paquete no necesitas cargar una carpeta `.github`: GitHub Pages publicará directamente desde `main` y `/ (root)`. Conserva `index.html` en la raíz y la estructura de `assets`.

Si después utilizas una computadora, también puedes cargar el proyecto con GitHub Desktop.

## 4. GoDaddy y DNS

Consulta el archivo `CONFIGURAR-DOMINIO-GODADDY.md`. El proyecto usa el dominio raíz `ambulanciasmedicalmarc.lat`. El registro `CNAME` ya está incluido en la raíz del proyecto.

## 5. Datos que todavía requieren confirmación del propietario

No inventé información comercial ni legal. Antes de hacer publicidad o recibir solicitudes reales:

- Completa los campos entre corchetes de `aviso-de-privacidad.html`: razón social/nombre legal, domicilio o domicilio para notificaciones, correo de privacidad, procedimiento ARCO y fecha.
- Confirma qué municipios del Estado de México se atienden realmente. El contenido presenta zonas como referencias para solicitar cotización y aclara que cada ruta se valida.
- Confirma los servicios, unidades, equipamiento, horarios y disponibilidad que Medical Marc puede ofrecer.
- Confirma que las cinco imágenes y cualquier persona, recinto o emblema visible cuentan con autorización para su uso comercial.
- Si se desea activar Google Ads, completa `googleAdsId` y las etiquetas de conversión reales en `assets/js/config.js`, publica y acepta la medición desde el banner. No uses valores de ejemplo.

**Importante:** el aviso de privacidad contiene campos legales pendientes. La web se puede subir a GitHub para revisión técnica, pero completa y valida el aviso antes de usar el formulario para captar datos personales en producción.

## 6. SEO y Google

- Envía `https://ambulanciasmedicalmarc.lat/sitemap.xml` en Google Search Console.
- Verifica el dominio con el registro TXT que Google proporcione.
- Solicita inspección de la página principal y de las páginas de servicios.
- Completa el Perfil de Negocio de Google con nombre, teléfono, horarios y áreas reales.
- Mantén consistentes el nombre comercial, teléfono, sitio y cobertura.
- Consigue enlaces y menciones legítimas de hospitales, organizaciones, directorios relevantes y clientes con autorización.
- Publica información útil y original sobre traslados hospitalarios, preparación de rutas y cobertura de eventos.
- Mide en Search Console las consultas que generan impresiones y clics y mejora el contenido según los datos.

El SEO no garantiza el primer lugar ni una fecha de indexación. La clasificación depende de relevancia, calidad, competencia, autoridad, ubicación del usuario y otros sistemas de Google.

## 7. Google Ads y medición

En `assets/js/config.js`:

```js
googleAdsId: "AW-ID-REAL",
googleAdsConversions: {
  call: "AW-ID-REAL/ETIQUETA_LLAMADA",
  whatsapp: "AW-ID-REAL/ETIQUETA_WHATSAPP",
  quote: "AW-ID-REAL/ETIQUETA_COTIZACION"
}
```

Los valores anteriores son ejemplos de formato, no credenciales. Reemplázalos únicamente con datos reales de la cuenta.

Los eventos registran acciones de intención:
- `call_click`
- `whatsapp_click`
- `quote_whatsapp_open`
- `assistant_open`

Un clic no demuestra que la llamada fue contestada ni que el usuario envió el mensaje. Para medir ventas o cotizaciones calificadas, utiliza seguimiento comercial/CRM y conversiones offline cuando corresponda.

## 8. Funciones del asistente MARC

El asistente usa respuestas locales por reglas, no un modelo de IA ni servicios externos. Puede orientar sobre:
- Cotizaciones y datos de ruta.
- Traslados hospitalarios.
- Traslados foráneos desde CDMX.
- Solicitudes en CDMX y Edomex.
- Cobertura de eventos.
- Contacto y preguntas frecuentes.

No ofrece diagnóstico, tarifas, tiempos de llegada ni disponibilidad en vivo. En una emergencia vital indica llamar al 911.

## 9. Estructura de archivos

- `index.html`: página principal.
- `ambulancias-particulares-cdmx.html`: landing page CDMX.
- `ambulancias-estado-de-mexico.html`: landing page Estado de México.
- `traslados-foraneos-desde-cdmx.html`: landing page de traslados foráneos.
- `traslados-hospitalarios.html`: landing page de traslados hospitalarios.
- `cobertura-medica-eventos.html`: landing page de eventos.
- `aviso-de-privacidad.html`: aviso pendiente de completar.
- `assets/css/site.css`: estilos responsive.
- `assets/js/app.js`: menú, formulario, geolocalización opcional, WhatsApp, asistente, consentimiento y medición.
- `assets/js/config.js`: números de contacto y configuración de Ads.
- `assets/img/`: fotografías, carteles, logotipo oficial, iconos PWA y ExeptedTech.
- `sw.js`: service worker PWA.
- `manifest.webmanifest`: configuración instalable.
- `CNAME`: dominio personalizado.




## Actualización de identidad y servicio de enfermeras cuidadoras (29-11-2026)

- Se integró el logotipo oficial suministrado por Medical Marc en encabezados y pies de página.
- Se renovaron los iconos de aplicación y la imagen social Open Graph.
- Se incorporó la campaña gráfica de Enfermeras Cuidadoras a Servicios, Galería y formulario de cotización.
- Se añadieron animaciones de aparición al desplazarse, microanimaciones y señal luminosa decorativa; se respeta `prefers-reduced-motion`.
- Se incrementó la versión del service worker para actualizar los recursos en dispositivos que ya hayan visitado el sitio.
