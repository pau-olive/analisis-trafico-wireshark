# Análisis de Tráfico de Red: DHCP, DNS y HTTP

![Portada del proyecto](cover.png)

## Descripción del Proyecto
Proyecto personal de **Ciberseguridad y Redes** centrado en el análisis de protocolos de comunicación básicos de internet mediante el análisis de tráfico en tiempo real.

El proyecto aborda la comprensión profunda de la asignación dinámica de direcciones IP (proceso DORA), la resolución de nombres de dominio y, críticamente, la interceptación de credenciales enviadas a través de formularios HTTP no cifrados, simulando un ataque Man-In-The-Middle (MITM).

---

## Características Principales
- **Análisis del Protocolo DHCP**: Inspección de puertos 67/68 UDP y desglose del proceso DORA completo (Discover, Offer, Request, ACK).
- **Resolución DNS**: Consultas tipo A y AAAA hacia servidores públicos e inspección de respuestas.
- **Auditoría de Vulnerabilidades Web**: Comparativa práctica de envío de credenciales por HTTP (texto plano) vs HTTPS (cifrado TLS).
- **13 capturas de evidencia** del proceso completo de intercepción en Wireshark.
- Entorno **100% reproducible en local**

---

## Tecnologías y Herramientas Utilizadas
- **Herramientas de Análisis de Tráfico**
  - Wireshark
- **Protocolos Analizados**
  - DHCP (UDP/67-68)
  - DNS (UDP/53)
  - HTTP (TCP/80)
- **Conceptos de Seguridad**
  - Man-In-The-Middle (MITM)
  - Follow HTTP Stream

---

## Objetivos Alcanzados
- Identificación de los 4 pasos del proceso de asignación de IPs automáticas por un servidor DHCP.
- Inspección de los paquetes broadcast a nivel de red (`255.255.255.255`).
- Visualización de la consulta y respuesta DNS del dominio xtec.cat.
- Captura e intercepción exitosa de credenciales (usuario `admin`, contraseña `1234`) transmitidas en texto plano mediante una petición POST.

---

## Proceso de Configuración (Resumen)

### 1. Interceptación DHCP
- Activación de interfaz en Wireshark y configuración de filtro de protocolo DHCP.
- Reinicio de la conexión de red del cliente para forzar el reinicio de la asignación.
- Detección de transacción `0x3edaa660` y la IP asignada `10.0.2.15`.

### 2. Resolución DNS
- Realización de consulta desde el cliente hacia DNS autoritativo (o público de Google `8.8.8.8`).
- Captura y traducción de los campos de paquetes tipo A.

### 3. Explotación MITM de HTTP
- Levantamiento de servidor local en el puerto 8080 con formulario vulnerable de login.
- Aplicación del filtro `http` en Wireshark.
- Ejecución de un "Follow HTTP Stream" en el paquete `POST` y visualización del payload `HTML Form URL Encoded`.

---

## Aplicaciones Prácticas
- Diagnóstico de problemas de red en redes corporativas (DORA timeouts, DNS errors).
- Concienciación en seguridad para desarrolladores web sobre el peligro del transporte sin SSL/TLS.
- Realización de auditorías de red para encontrar sistemas de legado operando en texto plano.

---

## Conclusión
Este proyecto evidencia de manera práctica por qué la migración hacia comunicaciones encriptadas (HTTPS) no es opcional sino indispensable, permitiendo visualizar la vulnerabilidad inherente de protocolos clásicos frente a escuchas pasivas y Man-In-The-Middle en redes locales.

⭐ Si te interesa la ciberseguridad o la infraestructura de redes, ¡dale una estrella al repositorio!

---

## Capturas del Proceso Completo

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 15px; margin: 30px 0;">

<img src="screenshots/screenshots (1).png" alt="Captura Wireshark 1">
<img src="screenshots/screenshots (2).png" alt="Captura Wireshark 2">
<img src="screenshots/screenshots (3).png" alt="Captura Wireshark 3">
<img src="screenshots/screenshots (4).png" alt="Captura Wireshark 4">
<img src="screenshots/screenshots (5).png" alt="Captura Wireshark 5">
<img src="screenshots/screenshots (6).png" alt="Captura Wireshark 6">
<img src="screenshots/screenshots (7).png" alt="Captura Wireshark 7">
<img src="screenshots/screenshots (8).png" alt="Captura Wireshark 8">
<img src="screenshots/screenshots (9).png" alt="Captura Wireshark 9">
<img src="screenshots/screenshots (10).png" alt="Captura Wireshark 10">
<img src="screenshots/screenshots (11).png" alt="Captura Wireshark 11">
<img src="screenshots/screenshots (12).png" alt="Captura Wireshark 12">
<img src="screenshots/screenshots (13).png" alt="Captura Wireshark 13">

</div>

---

**Autor**: Pau Olivé Moreno
**Fecha**: Marzo 2026
