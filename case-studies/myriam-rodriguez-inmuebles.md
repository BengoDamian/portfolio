# Myriam Rodríguez Inmuebles · plataforma inmobiliaria

**Estado:** Plataforma en producción  
**Mi participación:** Desarrollo y mantenimiento técnico de la plataforma.

[Sitio o presentación pública](https://www.myriamrodriguez.com.ar/) · [Volver al portfolio](../README.md)

---

## El problema

La gestión de propiedades, imágenes y consultas necesita un sistema centralizado, con un sitio público y una interfaz privada que pueda mantener el negocio.

## Mi aporte y solución

- Catálogo público de propiedades con fichas individuales.
- Panel de gestión de contenidos, propiedades e imágenes.
- Captación de consultas y notificaciones.
- Migración de almacenamiento de imágenes y respaldo/restauración de datos.

## Decisiones técnicas

- Separación de sitio público y administración autenticada.
- Modelo relacional para propiedades, imágenes y consultas.
- Migración de imágenes a almacenamiento de objetos, conservando referencias.
- Respaldos comprobados con restauración de prueba y verificación de integridad.

## Tecnologías

Next.js, TypeScript, Tailwind CSS, Prisma, PostgreSQL, NextAuth, Resend, Cloudflare R2 y Vercel.

## Estado, evidencia y límites

Sitio público y flujos de consulta operativos. Se realizó una restauración de prueba del respaldo; se omiten cifras internas de registros, archivos y consultas por confidencialidad.

---

[Volver al portfolio](../README.md)
