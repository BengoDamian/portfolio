# Quirvo · timbre digital QR

**Estado:** MVP implementado en varios edificios reales  
**Mi participación:** Cofundador y responsable del desarrollo tecnológico.

[Sitio o presentación pública](https://quirvo.com.ar/) · [Volver al portfolio](../README.md)

---

## El problema

La comunicación entre visitantes y residentes suele depender de instalaciones físicas, cables o intermediarios. Digitalizar el timbre permite reducir esa dependencia y organizar las interacciones.

## Mi aporte y solución

- Timbre mediante QR sin necesidad de instalación por parte del visitante.
- Notificaciones y chat asociados a cada visita.
- Gestión de unidades, residentes, roles y permisos.
- Validación contextual de ubicación y ciclo de vida de eventos.

## Decisiones técnicas

- Evento persistente con estado explícito y mensajes asociados.
- Separación entre comunicación, permisos y notificaciones.
- Validaciones de ubicación y reducción de llamadas repetidas.
- Diseño adaptado a unidades individuales y entradas compartidas.

## Arquitectura de alto nivel

```mermaid
flowchart LR
    V["Visitante"] --> QR["QR de entrada"]
    QR --> E["Evento de visita"]
    E --> N["Notificación"]
    N --> R["Residente"]
    V <--> C["Chat asociado"]
    R <--> C
    C --> E
    E --> F["Cierre de evento"]
```

## Tecnologías

Next.js, TypeScript, Supabase Auth, PostgreSQL, RLS, PWA, Web Push y Telegram en la evolución del producto.

## Estado, evidencia y límites

Flujo visitante–residente operativo en edificios reales. El producto sigue evolucionando; no se publican ubicaciones, datos de residentes ni detalles de seguridad internos.

---

[Volver al portfolio](../README.md)
