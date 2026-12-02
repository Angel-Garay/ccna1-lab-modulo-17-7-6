# Documentación y Resolución: Packet Tracer 17.7.6 (CCNA 1)

## Parte 1: Preguntas del Laboratorio y Soluciones (Comandos)

### Paso 1: Conectividad desde PC-01

* **¿Fueron correctos los pings al gateway predeterminado (172.16.1.1), al servidor web (209.165.201.2) y a PC-02, PC-A y PC-B?**
  ```bash
  # Luego de corregir la IP/Gateway local en PC-01 (172.16.1.3 / 255.255.255.0 / GW 172.16.1.1):
  ping 172.16.1.1      # Exitoso (Gateway)
  ping 209.165.201.2   # Exitoso (Servidor Web)
  ping 172.16.1.4      # Exitoso (PC-02)
  ping 172.16.2.3      # Exitoso (PC-A - tras corregir G0/1 en R1) - Exito posible luego del paso 3
  ping 172.16.2.4      # Exitoso (PC-B - tras corregir G0/1 en R1) - Exito posible luego del paso 3
  ```

* **¿Puede PC-01 tener acceso a `www.cisco.pka` y mediante la IP `209.165.201.2`?**
  ```bash
  # Verificación de resolución DNS y acceso web:
  ipconfig /all        # Verifica DNS1 configurado en 209.165.201.3 - ifconfig (En Linux instalando net-tools anteriormente)
  nslookup www.cisco.pka
  # Resultado: Acceso exitoso tanto por URL (http://www.cisco.pka) como por IP (http://209.165.201.2). - Exito posible luego del paso 3
  ```

---

### Paso 2: Conectividad desde PC-02

* **¿Fueron correctos los pings al gateway predeterminado (172.16.1.1), al servidor web (209.165.201.2) y a PC-01, PC-A y PC-B?**
  ```bash
  # Luego de corregir la configuración IP/Gateway local en PC-02 (172.16.1.4 / 255.255.255.0 / GW 172.16.1.1):
  ping 172.16.1.1      # Exitoso (Gateway)
  ping 209.165.201.2   # Exitoso (Servidor Web)
  ping 172.16.1.3      # Exitoso (PC-01)
  ping 172.16.2.3      # Exitoso (PC-A - tras corregir G0/1 en R1) - Exito posible luego del paso 3
  ping 172.16.2.4      # Exitoso (PC-B - tras corregir G0/1 en R1) - Exito posible luego del paso 3
  ```

* **¿Puede PC-02 tener acceso a `www.cisco.pka` y mediante la IP `209.165.201.2`?**
  ```bash
  # Verificación DNS y acceso web:
  ipconfig /all        # DNS1 configurado en 209.165.201.3
  # Resultado: Acceso exitoso tanto por URL (http://www.cisco.pka) como por IP (http://209.165.201.2). - Exito posible luego del paso 3
  ```

---

### Paso 3: Conectividad desde PC-A

* **¿Fueron correctos los pings al servidor web (209.165.201.2), puerta de enlace (172.16.2.1), PC-B, PC-01 y PC-02?**
  ```bash
  # Acceso por SSH a R1 desde PC-02 para corregir la interfaz G0/1 que tenía 172.168.2.1, cuando la correcta es: 172.168.2.1
  # Importante: es necesario ingresar al R1 porque todas las configuraciones del lado de PC-A y PC-B eran las correctas
  ssh -l Admin01 172.16.1.1
  # Contraseña: cisco12345
  enable
  configure terminal
  interface GigabitEthernet0/1
  ip address 172.16.2.1 255.255.255.0
  no shutdown
  end

  # Verificación desde PC-A (172.16.2.3 / GW 172.16.2.1):
  ping 172.16.2.1      # Exitoso (Gateway)
  ping 209.165.201.2   # Exitoso (Servidor Web)
  ping 172.16.2.4      # Exitoso (PC-B)
  ping 172.16.1.3      # Exitoso (PC-01)
  ping 172.16.1.4      # Exitoso (PC-02)
  ```

* **¿Puede PC-A tener acceso a `www.cisco.pka` y mediante la IP del servidor web?**
  ```bash
  # Verificación DNS y acceso web:
  ipconfig /all        # DNS1 configurado en 209.165.201.3
  # Resultado: Acceso exitoso tanto por URL (http://www.cisco.pka) como por IP (http://209.165.201.2).
  ```

---

### Paso 4: Conectividad desde PC-B

* **¿Fueron correctos los pings al servidor web (209.165.201.2), puerta de enlace (172.16.2.1), PC-A, PC-01 y PC-02?**
  ```bash
  # Una vez corregida G0/1 en R1 (172.16.2.1), desde PC-B (172.16.2.4 / GW 172.16.2.1):
  # Importante: al igual que PC-A todas las configuraciones del lado de la PC estaban correctas. Debido a esto es que fue necesario ingresar al R1
  ping 172.16.2.1      # Exitoso (Gateway)
  ping 209.165.201.2   # Exitoso (Servidor Web)
  ping 172.16.2.3      # Exitoso (PC-A)
  ping 172.16.1.3      # Exitoso (PC-01)
  ping 172.16.1.4      # Exitoso (PC-02)
  ```

* **¿Puede PC-B tener acceso a `www.cisco.pka` y mediante la dirección IP del servidor web?**
  ```bash
  # Diagnóstico inicial (con DNS2 = 209.165.201.4):
  nslookup www.cisco.pka   # Falla la resolución de nombres en DNS2
  # Acceso por IP http://209.165.201.2 -> Exitoso
  # Acceso por URL http://www.cisco.pka -> Falla con DNS2; Exitoso al cambiar DNS a 209.165.201.3 (DNS1)
  
  ```

* **¿Podrían resolverse todos los problemas en PC-B y seguir utilizando DNS2? Si no, ¿qué tendría que hacer?**
  ```bash
  # Importante: la solucion de cambiar a DNS1 es local y no es la que quizas la empresa necesita. Por algo para esa PC-02 le ingreso otros DNS, por esto es que se tiene que informar que para resolverlo correctamente hay que comunicarse con el ISP que tiene el R2 y los demas servicios como WEB y DNS
  ```

---

## Parte 2: Resumen y Fundamentación de la Metodología (Paso a Paso)

Para resolver el incidente se utilizó la metodología "de las capas inferiores de red hacia las superiores", aislando primero los problemas locales de cada equipo antes de revisar el enrutamiento y los servicios de aplicación.

### 1. Diagnóstico y corrección de identidad en los hosts (`PC-01` y `PC-02`)
* **Fundamentación:** Ningún dispositivo puede comunicarse con su red local ni salir hacia otras redes si su propia dirección IP o su puerta de enlace predeterminada no coinciden con la subred a la que pertenece físicamente.
* **Acción realizada:** Se inspeccionó cada equipo mediante `ipconfig` y la pestaña **IP Configuration**. Se detectó que `PC-01` y `PC-02` tenían errores en su direccionamiento local hacia el router `R1` (por ejemplo, direcciones o gateways mal cargados respecto a la tabla de asignación). Se corrigieron manualmente en cada PC para que `PC-01` quedara con `172.16.1.3` y `PC-02` con `172.16.1.4`, ambas con máscara `255.255.255.0` y gateway `172.16.1.1`. Con esto recuperaron conectividad inmediata con `R1` y hacia Internet.

### 2. Diagnóstico del enlace LAN y corrección en el Router `R1` (`PC-A` y `PC-B`)
* **Fundamentación:** Al probar conectividad desde `PC-A` y `PC-B`, ambas tenían bien configurados sus parámetros locales (`172.16.2.3` y `172.16.2.4` con gateway `172.16.2.1`) y sus enlaces físicos estaban activos (en verde), pero fallaba el ping hacia su gateway `172.16.2.1`. Cuando dos hosts bien configurados en la misma LAN no alcanzan su puerta de enlace, el problema está en la interfaz del router.
* **Acción realizada:** Como se nos pide el acceso de forma remota a `R1`, se ingresó vía **SSH** desde una PC con conectividad (`PC-02`). Al auditar las interfaces con `show ip interface brief`, se descubrió que `GigabitEthernet0/1` tenía asignada la IP `172.16.3.1` en lugar de `172.16.2.1` (dejando a `R1` en una subred distinta a la de `PC-A` y `PC-B`). Se corrigió la IP de `G0/1` a `172.16.2.1 255.255.255.0`, restableciendo la comunicación entre ambas redes internas y hacia el exterior.

### 3. Pruebas de Capa de Aplicación (Web/DNS) y Criterio de Escalamiento (`PC-B`)
* **Fundamentación:** Una vez que todas las PC respondieron al `ping` hacia `209.165.201.2` (confirmando conectividad IP de extremo a extremo), se probó la navegación web. Todas las máquinas accedieron por dirección IP (`http://209.165.201.2`), demostrando que el servidor web funcionaba. Sin embargo, `PC-B` no lograba abrir `http://www.cisco.pka` por nombre de dominio.
* **Acción realizada:** Al revisar `ipconfig /all`, se identificó que `PC-B` era la única configurada con el nuevo servidor `DNS2` (`209.165.201.4`), mientras que el resto apuntaba a `DNS1` (`209.165.201.3`). Esto confirma que `DNS2` no está resolviendo el dominio tras la actualización mencionada en el escenario. Como el alcance del administrador local no incluye acceso a `R2` ni a los servidores en la nube del ISP, la solución definitiva no puede aplicarse en `DNS2`: se optó por **mitigar el problema localmente** cambiando el DNS de `PC-B` a `209.165.201.3` (`DNS1`) y **documentar el incidente de `DNS2` para escalarlo** al equipo responsable de los servidores externos.