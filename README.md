# Diseño de Red Campus con Segmentación por VLANs (Laboratorio / Simulación)

Memoria técnica y topología de referencia desarrollada en **Cisco Packet Tracer** para un campus universitario multi-edificio con convergencia de datos y voz IP.

## Alcance del proyecto
- **Infraestructura proyectada:** 299 nodos (216 de datos y 83 de voz IP), distribución tipo estrella extendida / MDF-IDF y segmentación en 10 VLANs.
- **Normas de referencia:** IEEE 802.1Q, ANSI/TIA-568-D y ANSI/TIA-606-B.
- **Gestión:** SVI en VLAN 99 para administración remota de switches.

## Esquema VLSM recalculado (versión de portafolio)
| VLAN | Área | Red / Prefijo | Gateway |
| :--- | :--- | :--- | :--- |
| 10 | Administración | `10.10.4.0/25` | `10.10.4.1` |
| 20 | Académica | `10.10.2.0/24` | `10.10.2.1` |
| 30 | RH | `10.10.5.0/27` | `10.10.5.1` |
| 40 | Finanzas | `10.10.5.32/27` | `10.10.5.33` |
| 50 | TI | `10.10.5.64/27` | `10.10.5.65` |
| 60 | Vinculación | `10.10.4.128/26` | `10.10.4.129` |
| 70 | Académico especializado | `10.10.4.192/26` | `10.10.4.193` |
| 80 | Servicios | `10.10.3.0/24` | `10.10.3.1` |
| 99 | AdminRed (Gestión) | `10.10.5.96/28` | `10.10.5.97` |
| 100 | Voz | `10.10.6.0/24` | `10.10.6.1` |

## Auditoría y mejoras identificadas
Como parte de la preparación de este portafolio a partir de la memoria académica original, se documentaron las siguientes correcciones para un entorno real:
- Unificar el criterio de núcleo/enrutamiento (evitar mezclar *Router-on-a-stick* con esquemas de core multicapa o conteos contradictorios de switches).
- Corregir el ID de red de la VLAN 70 (`.192/26` en lugar de `.194`) y alinear las máscaras/gateways de Voz (VLAN 100) y subinterfaces.
- Migrar el acceso remoto VTY de `telnet` a `SSH` y restringir/reubicar puertos en VLAN 1.

## Estructura del repositorio
- `diagramas/` — planos y topologías limpias (PNG/PDF).
- `tablas/` — asignación de puertos por switch y direccionamiento de gestión.
- `configs/` — extractos de referencia en Cisco IOS (sin credenciales reales).
- `*.pkt` — topología de simulación en Cisco Packet Tracer.

## Contexto académico
Proyecto de la materia *Conmutación y Enrutamiento de Redes de Datos* (TecNM - Campus Colima).
