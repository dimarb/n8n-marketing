

# Automatizaciones n8n - Marketing y Postventa

Este repositorio contiene dos automatizaciones clave de n8n diseñadas para mejorar la experiencia del cliente y la segmentación de leads en HubSpot.

---

## 1. Postventa Automatizada

### Descripción General

Esta automatización gestiona el flujo completo de comunicación post-compra con los clientes. Implementa una estrategia de engagement progresivo que incluye agradecimiento, recolección de feedback y promoción de productos complementarios.

### Funciones Principales

#### 🔔 Trigger: Google Sheets - Nueva Compra
- **Tipo**: Disparador basado en Google Sheets
- **Frecuencia**: Cada minuto
- **Propósito**: Monitorear continuamente nuevas compras registradas en Google Sheets
- **Datos esperados**: Email, nombre, ID de orden, producto, total

#### 📧 Email - Agradecimiento (Día 0)
- **Objetivo**: Confirmar la compra al cliente
- **Contenido**: 
  - Saludo personalizado
  - Resumen de detalles de la orden
  - Comunicación de que el pedido está siendo preparado
- **Personalización**: Utiliza variables dinámicas (nombre, email, número de orden, producto, total)

#### ⏱️ Wait - 3 Días
- **Duración**: 3 días de espera
- **Propósito**: Permitir que el cliente reciba y comience a usar el producto

#### 📋 Email - Encuesta NPS (Día 3)
- **Objetivo**: Medir satisfacción del cliente mediante Net Promoter Score
- **Contenido**:
  - Solicitud de evaluación en escala 0-10
  - Botones interactivos con colores que representan el nivel de satisfacción
  - Links directos que registran la puntuación en el sitio web
- **Propósito**: Capturar feedback y identificar clientes promotores vs. detractores

#### ⏱️ Wait - 7 Días
- **Duración**: 7 días adicionales desde la encuesta NPS
- **Propósito**: Permitir tiempo suficiente para que el cliente disfrute completamente del producto

#### 🛍️ Email - Cross-sell/Upsell (Día 10)
- **Objetivo**: Incrementar valor del cliente mediante recomendaciones de productos
- **Contenido**:
  - Productos complementarios basados en la compra anterior
  - Upgrade premium con descuento exclusivo
  - Pack de ahorro con múltiples productos
  - Oferta limitada a 48 horas
- **Estrategia**: Ofrece diferentes opciones de compra según las necesidades del cliente

### Flujo Visual

```
Google Sheets → Email Gracias → Wait 3 días → Email NPS → Wait 7 días → Email Cross-sell/Upsell
```

### Alcance y Beneficios

✅ **Automatización completa** del flujo de postventa sin intervención manual  
✅ **Engagement personalizado** con datos dinámicos del cliente  
✅ **Medición de satisfacción** mediante NPS  
✅ **Incremento de ingresos** mediante estrategia de cross-sell y upsell  
✅ **Experiencia del cliente mejorada** con comunicaciones oportunas  
✅ **Reducción de churn** mediante engagement proactivo  

### Requisitos de Configuración

- **Google Sheets OAuth2**: Conexión autenticada a la cuenta de Google Sheets
- **SMTP**: Configuración de servidor de correo saliente
- **URL base**: Reemplazar `https://tu-sitio.com` con tu dominio real
- **Email de envío**: Reemplazar `tu-email@empresa.com` con email real
- **Nombre empresa**: Reemplazar `[Tu Empresa]` en plantillas

---

## 2. Segmentación HubSpot - Evento Comportamiento

### Descripción General

Esta automatización captura eventos de comportamiento de usuarios en el sitio web y actualiza automáticamente sus perfiles en HubSpot con segmentos relevantes. Funciona en tiempo real para mantener actualizada la clasificación de leads y clientes.

### Funciones Principales

#### 🪝 Webhook - Recibe Evento
- **Tipo**: Webhook POST entrante
- **Endpoint**: `/evento-comportamiento`
- **Respuesta**: Inmediata (onReceived)
- **Propósito**: Recibir eventos de comportamiento del sitio web en tiempo real
- **Datos esperados**: Email, tipo de evento

#### 🔀 Switch Evento
- **Función**: Enrutador condicional que clasifica eventos
- **Eventos soportados**:
  - `page_view`: Visualización general del sitio
  - `pricing_view`: Visualización de página de precios
  - `demo_request`: Solicitud de demostración
  - `purchase`: Compra realizada

#### 📌 Tags de Segmentación en HubSpot

Cada evento se mapea automáticamente a un segmento de cliente en HubSpot:

| Evento | Segmento | Descripción |
|--------|----------|-------------|
| `page_view` | **interes_general** | Usuario explorador inicial, bajo nivel de intención |
| `pricing_view` | **alta_intencion** | Usuario que visualiza precios, intención media-alta |
| `demo_request` | **lead_caliente** | Usuario interesado activamente, está considerando compra |
| `purchase` | **cliente** | Usuario que ha completado una compra |

### Flujo Visual

```
Webhook → Switch Evento → [4 rutas paralelas según evento] → HubSpot Update
```

### Alcance y Beneficios

✅ **Segmentación automática** sin intervención manual  
✅ **Datos en tiempo real** que se actualizan inmediatamente  
✅ **Base de datos limpia** en HubSpot con información comportamental  
✅ **Scoring inteligente** de leads basado en acciones reales  
✅ **Integración webhook** flexible para múltiples fuentes de eventos  
✅ **Personalización de marketing** basada en comportamiento actual  
✅ **Sales enablement** con información clara del intención del lead  

### Cómo funciona la Integración

1. **Evento ocurre** en el sitio web (página view, pricing view, etc.)
2. **Webhook recibe** la solicitud HTTP POST con datos del usuario
3. **Switch evalúa** el tipo de evento recibido
4. **HubSpot se actualiza** automáticamente con el nuevo segmento
5. **Workflows de HubSpot** pueden activarse basados en segmento

### Requisitos de Configuración

- **HubSpot API**: Credenciales autenticadas en n8n
- **Propiedad personalizada**: Campo `segmento` debe existir en HubSpot (tipo: selector)
- **Valores de propiedad**: Crear los 4 valores de segmento en HubSpot:
  - `interes_general`
  - `alta_intencion`
  - `lead_caliente`
  - `cliente`
- **Implementación sitio web**: Código JavaScript para enviar eventos al webhook
- **Webhook URL**: Usar URL generada por n8n: `https://{tu-n8n-instance}/webhook/evento-comportamiento`

---

## 🔗 Integración entre Automatizaciones

Aunque son independientes, estas dos automatizaciones trabajan mejor juntas:

```
Sitio Web (eventos) → Segmentación HubSpot
                              ↓
                        [Cliente identificado]
                              ↓
                    Google Sheets + Postventa
                              ↓
                  [Secuencia automática de emails]
                              ↓
                    [Mayor engagement y conversión]
```

**Caso de uso completo:**

1. Usuario llena un formulario y realiza una compra
2. Evento `purchase` enviado al webhook de segmentación
3. HubSpot actualiza contacto con segmento `cliente`
4. Compra se registra en Google Sheets
5. Workflow de Postventa inicia automáticamente
6. Cliente recibe secuencia de emails (gracias, NPS, cross-sell)

---

## 📋 Datos Requeridos

### Para Postventa Automatizada

| Campo | Tipo | Ejemplo | Obligatorio |
|-------|------|---------|------------|
| `email` | String | customer@example.com | ✅ Sí |
| `nombre` | String | Juan García | ✅ Sí |
| `orden_id` | String/Number | ORD-12345 | ✅ Sí |
| `producto` | String | Premium Plan | ✅ Sí |
| `total` | Number | 299.99 | ✅ Sí |

### Para Segmentación HubSpot

| Campo | Tipo | Ejemplo | Obligatorio |
|-------|------|---------|------------|
| `email` | String | customer@example.com | ✅ Sí |
| `event` | String | page_view, pricing_view, demo_request, purchase | ✅ Sí |

---

## ⚙️ Configuración Recomendada

### 1. Variables de Entorno (si aplica)
```
HUBSPOT_API_KEY=your-api-key
GMAIL_ACCOUNT=your-email@gmail.com
WEBHOOK_URL=https://your-n8n-instance.com/webhook/
```

### 2. Pruebas Iniciales

**Para Postventa:**
- Registrar una fila de prueba en Google Sheets
- Verificar que el email de agradecimiento se envíe correctamente
- Monitorear logs de ejecución en n8n

**Para Segmentación:**
- Hacer una solicitud POST de prueba al webhook
- Verificar que HubSpot se actualice con el segmento correcto
- Validar formato de datos enviados

---

## 📊 Métricas a Monitorear

### Postventa Automatizada
- **Tasa de entrega de emails**: % de emails enviados exitosamente
- **Tasa de apertura**: % de emails abiertos
- **Tasa de click**: % de clicks en links NPS y cross-sell
- **Conversion rate**: % de clicks que resultan en compra
- **Revenue por email**: Ingresos generados por cross-sell/upsell

### Segmentación HubSpot
- **Eventos procesados**: Número de eventos recibidos
- **Precisión de segmentación**: % de contactos correctamente etiquetados
- **Tiempo de actualización**: Latencia desde evento a actualización en HubSpot
- **Distribución por segmento**: Cantidad de contactos en cada segmento

---

## 🐛 Troubleshooting

### Postventa no dispara
- Verificar permisos de Google Sheets OAuth2
- Revisar estructura de datos en Google Sheets
- Confirmar que el polling cada minuto está activo

### Emails no se envían
- Validar credenciales SMTP
- Revisar límites de envío del servidor
- Comprobar templating de variables dinámicas

### HubSpot no se actualiza
- Validar token API de HubSpot
- Confirmar que propiedad `segmento` existe en HubSpot
- Revisar formato de email en webhook

---

## 📚 Recursos Adicionales

- [Documentación n8n](https://docs.n8n.io)
- [API de HubSpot](https://developers.hubspot.com/docs/api/overview)
- [Google Sheets API](https://developers.google.com/sheets/api)

---

**Última actualización**: 14 de noviembre de 2025

---
By
<div align="center">
  <img src="./dimar-borda.png" alt="dimar-borda" width="300" height="300" />
</div>