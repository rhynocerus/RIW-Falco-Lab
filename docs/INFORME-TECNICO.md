# RIW Falco LAB | Informe técnico de evaluación inicial

**Autor:** Luis Alvarado | RHYNUS Interactive Works (RIW)  
**Fecha de ensayo:** 29 de noviembre de 2026  
**Estado:** Proyecto público · Evaluación técnica inicial  
**Alcance:** instalación y prueba funcional local de Falco Security en Linux Mint.

## 1. Objetivo y límites

Comprobar que Falco arranca con modern eBPF, expone un endpoint de salud solo en loopback y detecta una ejecución benigna mediante una regla temporal. Esta prueba no constituye una auditoría de seguridad, un análisis de amenazas reales ni un benchmark longitudinal.

## 2. Entorno y versiones

| Elemento | Valor observado |
|---|---|
| Distribución | Linux Mint 22.1 |
| Kernel | 6.8.0-151-generic |
| Arquitectura | x86_64 |
| Falco | 0.45.2 |
| Libs | 0.26.1 |
| Plugin API | 3.12.0 |
| Engine | 0.65.0 |
| Captura | modern eBPF |
| Servicio | `falco-modern-bpf.service` |

Captura: [01 · Instalación y servicio](../capturas/01-falco-instalacion.png).

## 3. Configuración de salud y compatibilidad

Se configuró el servidor de salud de Falco en `127.0.0.1:8768`. La prueba devolvió `{"status":"ok"}`. El puerto `8765` permaneció libre para otro servicio local. Esta observación prueba el estado del endpoint en el momento de la medición; no garantiza por sí sola la seguridad del equipo.

Captura: [02 · Endpoint de salud](../capturas/02-falco-servidor-salud.png).

## 4. Prueba de detección

Se utilizó un script benigno para provocar una ejecución de proceso. La primera regla experimental, basada en `proc.name = "riw_falco_test"`, no produjo una alerta observada; el nombre del proceso puede corresponder al intérprete y no al archivo de script. La condición revisada, basada en `proc.cmdline contains "riw_falco_test.sh"`, sí produjo una alerta.

**Resultado confirmado:** regla `RIW_FALCO_LAB_TEST`, severidad `Notice`, a las `19:56:23.678869799` (hora local de la sesión). La captura 03 es una ficha anonimizada derivada del registro original, no un volcado íntegro. Los originales se mantienen fuera del repositorio.

La regla experimental fue retirada y el archivo local de reglas volvió a su contenido original (`# Your custom rules!`). No se modificó el código fuente de Falco ni fue necesario un fork.

Captura: [03 · Detección confirmada](../capturas/03-falco-deteccion-confirmada.png).

## 5. Medición puntual de recursos

En la captura final disponible, el servicio estaba activo y se observaron los siguientes valores:

| Indicador | Medición |
|---|---:|
| `MemoryCurrent` | 99 205 120 bytes (94,61 MiB) |
| `MemoryPeak` | 108 883 968 bytes (103,84 MiB) |
| `CPUUsageNSec` | 22 630 186 000 ns (22,63 s acumulados) |
| `TasksCurrent` | 27 |
| `ActiveState` | `active` |

**Advertencia:** CPU acumulada no equivale a porcentaje de uso; la medición no permite estimar consumo promedio ni impacto prolongado.

Captura: [04 · Recursos](../capturas/04-falco-recursos.png).

## 6. Incidencias y consideraciones

- Tras un reinicio del servicio, una comprobación inmediata del endpoint falló y un reintento posterior devolvió respuesta satisfactoria. No se estableció un fallo persistente.
- Una aplicación de escritorio se cerró durante las pruebas y pudo abrirse de nuevo. No existe evidencia suficiente para atribuir ese cierre a Falco.
- No se ensayaron reglas de producción en conjunto, falsos positivos, cobertura ante ataques reales, resistencia a carga ni funcionamiento prolongado.

## 7. Privacidad, integridad y publicación

Las capturas se recortaron para excluir cabeceras del terminal, nombre del usuario y detalles de hardware no pertinentes. La captura 03 muestra una síntesis verificable del evento; el registro completo permanece local. No deben subirse `evidencias-privadas/`, tokens, rutas personales ni volcados sin revisión. La publicación pública del repositorio fue autorizada. Cualquier nueva evidencia debe revisarse antes de incorporarla.

## 8. Conclusión

**Prueba funcional satisfactoria dentro de su alcance:** Falco se mantuvo activo con modern eBPF, su endpoint de salud respondió en loopback y una regla temporal detectó la ejecución benigna prevista. El resultado justifica ampliar el laboratorio, pero no acredita protección integral ni rendimiento general del sistema.

## 9. Seguimiento: alerta de integridad de logs durante mantenimiento (1 de diciembre de 2026)

**Contexto:** tras una actualización de 97 paquetes mediante `sudo apt upgrade`, se consultó el estado de Falco y su registro reciente. La simulación previa indicaba 0 paquetes nuevos, 0 eliminaciones y 0 retenidos. La actualización incluyó bibliotecas del sistema, navegadores, NetworkManager y Grafana. No se realizó `autoremove`.

**Evento observado:** el servicio `falco-modern-bpf` respondió `active`. En `journalctl -u falco-modern-bpf --since "1 hour ago" --no-pager -n 25` apareció una advertencia con mensaje `Log files were tampered`, asociada a `/var/log/mintsystem.log`, evento `openat`, proceso `mint-adjust.py`, ejecutable `/usr/bin/python3.12`, proceso padre `mintsystem.post` y usuario efectivo `root`. La alerta por sí sola no prueba borrado ni alteración maliciosa del registro.

**Verificación de procedencia:** `dpkg -S /usr/lib/linuxmint/mintsystem/mint-adjust.py` devolvió `mintsystem: /usr/lib/linuxmint/mintsystem/mint-adjust.py`. Esto confirma la pertenencia de esa ruta al paquete instalado, no la integridad del contenido ejecutado.

**Verificación adicional:** se ejecutó `sudo dpkg -V mintsystem` y no produjo salida, por lo que `dpkg` no detectó discrepancias en los archivos verificables del paquete según sus metadatos. Esta comprobación no equivale a una auditoría forense completa ni verifica por sí sola el contenido histórico del registro.

**Clasificación actualizada:** actividad legítima de mantenimiento **probable**, con integridad del paquete verificada sin discrepancias detectadas; **probable falso positivo contextual** de la regla de Falco. No hay evidencia observada de manipulación maliciosa, aunque no se ha demostrado de forma concluyente la causa exacta del evento. La correlación adicional con los registros de instalación queda como mejora opcional.

**Decisión defensiva:** mantener las reglas de Falco activas; no introducir excepciones ni desactivar la detección. Se documenta el caso con datos técnicos mínimos, sin publicar volcados completos del sistema ni información sensible.
