# RIW Falco LAB

**Evaluación reproducible de Falco Security en Linux Mint**

**Autor:** Luis Alvarado | RHYNUS Interactive Works  
**Estado:** Proyecto público · Evaluación técnica inicial.

## Entorno
- Linux Mint 22.1; kernel 6.8.0-151-generic (x86_64).
- Falco 0.45.2, motor modern eBPF.
- Fecha de evaluación: 29 de noviembre de 2026.

## Resultados verificados
- Servicio `falco-modern-bpf.service` activo.
- Endpoint de salud restringido a `127.0.0.1:8768`, respuesta `HTTP 200` y `{"status":"ok"}`.
- Puerto 8765 liberado para CiberLab.
- Primera condición experimental con `proc.name`: sin alerta observada.
- Condición corregida con `proc.cmdline`: alerta `RIW_FALCO_LAB_TEST` de severidad `NOTICE` confirmada.
- Reglas locales originales restauradas.

## Recursos: medición puntual
- Memoria actual: 98 791 424 bytes (~94,2 MiB).
- Pico de memoria: 108 883 968 bytes (~103,8 MiB).
- CPU acumulada: 4,603919 segundos.
- Tareas: 27.

No son resultados de un benchmark prolongado.

## Incidencias y limitaciones
- Un cierre aislado de una aplicación de escritorio fue recuperado; no se ha demostrado relación causal con Falco.
- Tras un reinicio, el primer acceso al endpoint falló y el siguiente respondió correctamente.
- Una detección positiva no demuestra cobertura integral frente a amenazas.

## Protección de datos y próximos pasos
Los registros originales permanecen exclusivamente en el equipo local. El informe técnico y las cuatro capturas anonimizadas están disponibles en este repositorio público. No se ha realizado un fork ni modificado el código de Falco.

**Documentación:** [Informe técnico](docs/INFORME-TECNICO.md) · [Capturas revisadas](capturas/).

## Seguimiento de alertas (1 de diciembre de 2026)

Durante una actualización de 97 paquetes, Falco permaneció activo y notificó `Log files were tampered` al observar `mint-adjust.py` abriendo `/var/log/mintsystem.log`. `dpkg -S` confirmó que el script pertenece al paquete `mintsystem`. **Clasificación provisional:** mantenimiento legítimo probable, todavía sin verificación de integridad completada. No se desactivaron reglas. Véase [análisis y evidencias](docs/INFORME-TECNICO.md#9-seguimiento-alerta-de-integridad-de-logs-durante-mantenimiento-1-de-diciembre-de-2026).
