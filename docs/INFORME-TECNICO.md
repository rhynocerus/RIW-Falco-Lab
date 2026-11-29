# RIW Falco LAB | Informe técnico de evaluación inicial

**Autor:** Luis Alvarado | RHYNUS Interactive Works (RIW)  
**Ensayo:** 29 de noviembre de 2026  
**Estado:** revisión privada; publicación pública pendiente de autorización.

## Objetivo
Verificar instalación de Falco, arranque mediante modern eBPF, respuesta del endpoint de salud en loopback y detección de una ejecución benigna con regla temporal. No es auditoría integral ni benchmark.

## Entorno
Linux Mint 22.1, kernel 6.8.0-151-generic, x86_64. Falco 0.45.2; Libs 0.26.1; Plugin API 3.12.0; Engine 0.65.0. Servicio `falco-modern-bpf.service` activo.

## Endpoint
`127.0.0.1:8768/healthz` devolvió `{"status":"ok"}`; puerto 8765 libre. La comprobación describe un momento puntual, no garantiza seguridad global.

## Detección funcional
Primera condición experimental `proc.name = "riw_falco_test"`: sin alerta observada. Segunda condición `proc.cmdline contains "riw_falco_test.sh"`: alerta `RIW_FALCO_LAB_TEST` de severidad Notice a las 19:56:23.678869799 del 29/11/2026. Se ejecutó un script benigno. Las reglas locales originales fueron restauradas. No hubo cambios en el código de Falco ni fork.

## Recursos: medición puntual
| Campo | Resultado |
|---|---:|
| MemoryCurrent | 99 205 120 bytes (94,61 MiB) |
| MemoryPeak | 108 883 968 bytes (103,84 MiB) |
| CPUUsageNSec | 22 630 186 000 ns (22,63 s acumulados) |
| TasksCurrent | 27 |
| ActiveState | active |

La CPU acumulada no es porcentaje de utilización ni una media de carga.

## Incidencias y límites
Una consulta inmediata al endpoint tras reinicio falló y un reintento posterior funcionó. Una aplicación de escritorio se cerró durante la sesión y se recuperó; no hay evidencia de causalidad con Falco. No se midieron falsos positivos, cobertura integral, impacto prolongado ni ataques reales.

## Evidencias
Las capturas recortadas, pendientes de incorporarse al repositorio, se denominarán:
- [01 · Instalación](../capturas/01-falco-instalacion.png)
- [02 · Endpoint](../capturas/02-falco-servidor-salud.png)
- [03 · Detección](../capturas/03-falco-deteccion-confirmada.png)
- [04 · Recursos](../capturas/04-falco-recursos.png)

La tercera es una ficha derivada y anonimizada del evento, no el registro íntegro. Los originales privados no deben subirse.

## Conclusión
Prueba funcional satisfactoria dentro del alcance definido: servicio activo, endpoint de salud operativo en loopback y detección confirmada por regla temporal. No demuestra protección integral ni rendimiento general.
