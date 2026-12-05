# Calculadora ML · motor de pricing

**Estado:** Producto SaaS en producción  
**Mi participación:** Desarrollo tecnológico y evolución del producto en colaboración con Oriavisión.

[Sitio o presentación pública](https://calculadoraml.oriavision.com.ar/) · [Abrir aplicación](https://webapp.calculadoraml.oriavision.com.ar/) · [Volver al portfolio](../README.md)

---

## El problema

Los vendedores de Mercado Libre necesitan conocer el precio de publicación que cubra costo, comisiones, financiación y otras condiciones comerciales sin perder el margen objetivo.

## Mi aporte y solución

- Simulación de precios al contado, cuotas, descuentos y márgenes.
- Autenticación y gestión de suscripciones recurrentes.
- Procesamiento de eventos de pago mediante webhooks.
- Control de acceso y dispositivos.

## Decisiones técnicas

- Separación entre reglas de cálculo, interfaz y permisos.
- Autorización basada en base de datos con RLS.
- Softwares de pago y suscripción desacoplados mediante funciones y eventos.
- Estados de acceso explícitos y validación de dispositivos.

## Arquitectura de alto nivel

```mermaid
flowchart LR
    U["Usuario"] --> FE["Web app"]
    FE --> A["Autenticación"]
    FE --> DB["PostgreSQL + RLS"]
    FE --> EF["Edge Functions"]
    EF <--> MP["Mercado Pago"]
    MP -->|Eventos de pago| EF
    EF --> DB
    DB -->|Estado de acceso| FE
```

## Tecnologías

HTML, CSS, JavaScript, Supabase Auth, PostgreSQL, RLS, Realtime, Edge Functions, Mercado Pago y Cloudflare Pages.

## Estado, evidencia y límites

Producto comercial con usuarios reales. Se ha informado una base superior a 200 usuarios registrados; no se equipara esa cifra con suscriptores activos. Los cálculos son estimaciones sujetas a los parámetros y condiciones de venta.

---

[Volver al portfolio](../README.md)
