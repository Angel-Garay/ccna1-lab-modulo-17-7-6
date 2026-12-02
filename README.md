# ccna1-lab-modulo-17-7-6

Resolución y documentación técnica del lab: **Modulo:17.7.6** **CCNA 1: Introducción a Redes**

## Resumen del diagnóstico

Se aplicó una metodología de resolución de problemas por capas (desde los hosts locales hacia la red externa) para restablecer el acceso al servidor web

* **Hosts locales (`PC-01` y `PC-02`):** Corrección de parámetros IPv4 y gateway predeterminado (`172.16.1.1`).
* **Router `R1` (acceso vía SSH):** Reasignación de la interfaz `GigabitEthernet0/1` de `172.16.3.1` a `172.16.2.1/24` para restablecer la conectividad de `PC-A` y `PC-B`.
* **Resolución de nombres (`PC-B`):** `DNS2` (`209.165.201.4`) no resuelve el dominio. Dado que los servidores e infraestructura del ISP están fuera del alcance del administrador local, el incidente en `DNS2` se documenta para su **escalamiento** y se configura `DNS1` (`209.165.201.3`) como solución operativa en el host.

## Contenido del repositorio

* **Documentación completa (comandos y fundamentación):** `guia-basica-de-troubleshooting-packet-tracer-17_7_6.md`
* **Evidencias de verificación:** Capturas de pantalla (`*.jpg`) con pruebas de conectividad (`ping`, `ipconfig`, CLI de `R1` y navegador web).

## Entorno y licencia

* **Herramienta:** Cisco Packet Tracer
* **Licencia:** GPL-3.0
