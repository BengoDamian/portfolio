# Fichaje mediante QR · control de asistencia

**Estado:** Piloto en entorno controlado  
**Mi participación:** Desarrollo de una aplicación independiente de control de asistencia.

[Volver al portfolio](../README.md)

## El problema

Registrar entradas y salidas de manera ordenada, con validación de usuario y contexto, sin depender de procesos manuales de asistencia.

## Mi aporte y solución

- Autenticación y registro de entrada o salida mediante QR.
- Gestión de empleados, sedes, horarios y movimientos.
- Validación de cercanía y registro de auditoría.

## Decisiones técnicas

- Validar permisos y pertenencia desde el servidor.
- Mantener historial de movimientos y evitar duplicados ante reintentos.
- Reconocer limitaciones de la geolocalización; no tratarla como garantía absoluta de presencia.

## Tecnologías

Next.js, React, TypeScript, Supabase, PostgreSQL y RLS.

## Estado, evidencia y límites

Piloto funcional según documentación interna. No se publica su entorno de pruebas ni información de empleados, sedes o clientes.

[Volver al portfolio](../README.md)
