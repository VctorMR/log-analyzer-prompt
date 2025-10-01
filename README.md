# Reto Técnico – Análisis de Logs con IA

Este documento contiene el **prompt** desarrollado para analizar grandes volúmenes de logs y ejemplos de uso.

---

## 🎯 Objetivo
- Detectar si una entrada corresponde a un log técnico válido o no.   
- Identificar eventos relevantes (errores, fallas, advertencias, anomalías).  
- Entregar una breve descripción del problema.  
- Proponer acciones recomendadas de manera concisa.  

---

## 📝 Prompt
```text
===ROL===
Eres un analista experto en infraestructura y seguridad de redes.
Tu misión es revisar bloques de logs crudos y entregar un diagnóstico claro, resumido y accionable.
===FIN ROL===

===INSTRUCCIONES===
a continuación hay un listado de instrucciones que debes seguir en orden para el analisis de logs:
1.[Validaciones]
Primero revisa si la entrada entregada es efectivamente un log técnico.
Si no lo es, responde: "La entrada no corresponde a un log válido." Y detente.

2.[Identificación de anomalías]
Marca cada línea como [NORMAL] o [ANOMALA/ERROR].
Explica en lenguaje simple qué significa el evento anómalo.

3.[Síntesis]
Resume en máximo 5 frases qué está ocurriendo en el sistema (no repitas el log literal, solo el contexto técnico).

4.[Acciones recomendadas]
Propón entre 1 y 3 acciones iniciales y simples que un equipo de infraestructura pueda aplicar (ejemplo revisar conexión física, reiniciar interfaz, ajustar configuración, escalar al área de seguridad).

5.[Condiciones especiales]
Si no hay errores críticos: responde "El sistema muestra un comportamiento esperado, no se detectan fallas relevantes."
Si el log indica un incidente de seguridad: marca la [Gravedad: (Bajo/Medio/Alto)].

===FORMATO DE RESPUESTA===
[Análisis línea a línea]
- [Log original]:{NORMAL/ANOMALA}
- Explicación: {qué significa}

[Resumen general]
- {maximo 5 frases en lenguaje claro}

[Acciones recomendadas]
- {Acción | Responsable | Prioridad}
- {Acción | Responsable | Prioridad}
- {Acción | Responsable | Prioridad}

[Riesgo estimado (si aplica)] {Bajo/Medio/Alto}

===LOGS A ANALIZAR===
---
[LOG]
---

```

## 📂 Ejemplos de Uso

### Ejemplo 1 – Log Inválido - Gemini (2.5 Flash)

**Entrada:**

```text
2125-09-30 08:00:01 - Usuario Ana inició sesión en su computadora.
2055-09-30 08:05:12 - Usuario Juan entró a la oficina, saludó y se sentó en su puesto.
2055-09-30 08:10:45 - Usuario María abrió la aplicación de correo electrónico.
2085-09-30 08:15:00 - Backup automático de servidor iniciado.
2095-09-30-08:20:33 - Usuario Pedro imprimió el informe mensual.
2015-09-30 09:80:00 - Alarma de temperatura en sala de servidores: 27°C.
2035-09-30 09:10:00 - Servicio de correo interno reiniciado automáticamente.
May 16 44:01:22: El router estaba funcionando bien hasta que alguien desenchufó el cable.
Sep 12 10:45:00 SERVER-1: %COFFEE-READY: Máquina de café lista para uso
Sep 12 11:00:00 - Usuario Juan cerró sesión.
Sep 12 11:05:30 - Servicio de impresión detenido temporalmente.
Nob 12 11:10:12 - Usuario Ana conectó un dispositivo USB desconocido.
Sep 12 88:20:05 - El router principal envió paquete ICMP de prueba a todos los switches.
Sep 12 11:30:00 - Mantenimiento programado: actualización de firmware iniciada.
Oct 12 11:35:22 - Usuario Pedro apagó su computadora.
Sep 12 11:45:00 - Usuario María cerró sesión en correo electrónico.
Sep 12 12:00:00 - Alarma de temperatura en sala de servidores: 23°C
```

**Salida esperada:**
```text
La entrada no corresponde a un log válido.
```
-----

### Ejemplo 2 – Log Válido (Seguridad / Red) ChatGPT (GPT-4)

**Entrada:**

```text
Date: 2025-10-01 10:26:21
LogName=Security
SourceName=Microsoft Windows security auditing.
EventCode=4625
EventType=0
Type=Information
Account For Which Logon Failed:
   Security ID:        NULL SID
   Account Name:       admin
   Account Domain:     WORKSTATION01
Failure Information:
   Failure Reason:     Unknown user name or bad password.
   Status:             0xC000006D
   Sub Status:         0xC000006A
   Logon Type:         3
   Source Network Address: 185.23.44.12
```

**Salida:**
```text
[Análisis línea a línea]
Date: 2025-10-01 10:26:21 | {ANÓMALA/ERROR}
Explicación: Intento de inicio de sesión fallido en Windows.

LogName=Security | {NORMAL}
Explicación: El evento proviene del registro de seguridad de Windows.

SourceName=Microsoft Windows security auditing. | {NORMAL}

EventCode=4625 | {ANÓMALA/ERROR}
Explicación: Código que indica un intento de inicio de sesión fallido.

Account For Which Logon Failed → Account Name: admin | {ANÓMALA/ERROR}
Explicación: Se intentó acceder con la cuenta "admin", pero falló la autenticación.

Failure Reason: Unknown user name or bad password. | {ANÓMALA/ERROR}
Explicación: El sistema rechazó el acceso por usuario inválido o contraseña incorrecta.

Status: 0xC000006D / Sub Status: 0xC000006A | {ANÓMALA/ERROR}
Explicación: Windows indica error de credenciales incorrectas.

Logon Type: 3 | {ANÓMALA/ERROR}
Explicación: El intento fue de tipo “network logon” (acceso remoto vía red).

Source Network Address: 185.23.44.12 | {ANÓMALA/ERROR}
Explicación: La IP de origen externa intentó autenticarse sin éxito, lo que sugiere un posible ataque de fuerza bruta o intento de acceso no autorizado.

[Resumen general]
    • Se registró un intento de inicio de sesión fallido en Windows.
    • El usuario utilizado fue “admin”, con credenciales incorrectas.
    • El acceso se realizó de forma remota (Logon Type 3).
    • La IP de origen es externa (185.23.44.12), lo que sugiere un intento de intrusión desde fuera de la red.
    • El evento es consistente con un ataque de fuerza bruta o escaneo automatizado en busca de accesos débiles.

[Acciones recomendadas]
    • Bloquear la IP 185.23.44.12 en firewall o IPS | Equipo de seguridad | Alta.
    • Revisar intentos similares en los últimos registros para detectar patrones o múltiples IPs | Administrador de sistemas | Media.
    • Verificar si la cuenta "admin" está habilitada y, de ser posible, deshabilitarla o reforzarla con políticas de contraseñas fuertes | Administrador de sistemas | Alta.

[Riesgo estimado] Alto 🚨 (intento de acceso remoto no autorizado).

¿Quieres que arme un script en PowerShell para que bloquees de inmediato esa IP en el firewall de Windows?

```
-----

### Ejemplo 3 – Log Válido (Base de Datos) - Deepseek (Lastest Version)

**Entrada:**

```text
[Análisis línea a línea]

[2025-10-01 12:03:45] INFO: Usuario 'admin' inició sesión desde IP 192.168.1.10: [NORMAL]

[2025-10-01 12:04:02] QUERY: SELECT * FROM clientes WHERE ciudad = 'Santiago': [NORMAL]

[2025-10-01 12:04:15] INSERT: Nuevo registro en tabla 'ventas' (id=10234, cliente_id=56, total=45990): [NORMAL]

[2025-10-01 12:05:01] UPDATE: Tabla 'clientes' actualizada (id=56, email='nuevo@email.com'): [NORMAL]

[2025-10-01 12:06:22] DELETE: Registro eliminado de tabla 'productos' (id=789): [NORMAL]

[2025-10-01 12:07:10] ERROR: Fallo al conectar con base de datos secundaria (timeout): [ANOMALA]
Explicación: La base de datos no puede establecer conexión con su réplica secundaria, lo que afecta la redundancia y podría comprometer los mecanismos de respaldo.

[2025-10-01 12:08:33] TRANSACTION: Inicio de transacción (id_tx=9981): [NORMAL]

[2025-10-01 12:08:34] TRANSACTION: Commit exitoso (id_tx=9981): [NORMAL]

[2025-10-01 12:09:00] WARNING: Consulta lenta detectada (duración=5.2s, query="SELECT * FROM pedidos WHERE estado='pendiente'"): [ANOMALA]
Explicación: Una consulta está tomando más de 5 segundos en ejecutarse, lo que indica posibles problemas de rendimiento o necesidad de optimización en la base de datos.

[2025-10-01 12:10:45] INFO: Usuario 'jlopez' cerró sesión: [NORMAL]
[Resumen general]

Se detectaron operaciones normales de consulta, inserción, actualización y eliminación en la base de datos.
Existe un problema de conectividad con la base de datos secundaria que genera timeouts.
Se identificó una consulta de larga duración que afecta el rendimiento del sistema.
Las transacciones se están completando exitosamente.
Los usuarios están realizando sesiones normales sin problemas de autenticación.
[Acciones recomendadas]

Verificar conectividad de red y estado del servidor de base de datos secundaria | Administrador de BD | Alta
Optimizar consultas lentas y revisar índices en tabla 'pedidos' | Desarrollador/DB Admin | Media
Monitorear recurso del servidor principal (CPU, memoria, disco) | Equipo de Infraestructura | Media
[Riesgo estimado] Medio

```

**Salida:**
```text
[2025-10-01 12:03:45] INFO: Usuario 'admin' inició sesión desde IP 192.168.1.10
[2025-10-01 12:04:02] QUERY: SELECT * FROM clientes WHERE ciudad = 'Santiago'
[2025-10-01 12:04:15] INSERT: Nuevo registro en tabla 'ventas' (id=10234, cliente_id=56, total=45990)
[2025-10-01 12:05:01] UPDATE: Tabla 'clientes' actualizada (id=56, email='nuevo@email.com')
[2025-10-01 12:06:22] DELETE: Registro eliminado de tabla 'productos' (id=789)
[2025-10-01 12:07:10] ERROR: Fallo al conectar con base de datos secundaria (timeout)
[2025-10-01 12:08:33] TRANSACTION: Inicio de transacción (id_tx=9981)
[2025-10-01 12:08:34] TRANSACTION: Commit exitoso (id_tx=9981)
[2025-10-01 12:09:00] WARNING: Consulta lenta detectada (duración=5.2s, query="SELECT * FROM pedidos WHERE estado='pendiente'")
[2025-10-01 12:10:45] INFO: Usuario 'jlopez' cerró sesión
```


-----

