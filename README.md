# 🛡️ Portafolio de Ciberseguridad | Breinner Benítez

## 👨‍💻 Declaración Profesional

Ingeniero de Sistemas con interés en ciberseguridad, desarrollo backend y seguridad de infraestructura tecnológica. Analizo sistemas, aplicaciones, bases de datos e infraestructura organizacional, apoyándome en mis conocimientos de desarrollo backend para proteger los principios fundamentales de la seguridad de la información: **confidencialidad, integridad y disponibilidad - CIA**.

Me apasiona la detección de amenazas, el monitoreo de seguridad SIEM/IDS y el fortalecimiento de arquitecturas en la nube y entornos contenerizados. Busco profundizar continuamente en la respuesta ante incidentes y el análisis forense digital, desarrollando habilidades para diseñar soluciones resilientes que protejan los datos críticos, reduzcan riesgos operativos y fortalezcan la seguridad de las organizaciones.

---

## 📌 Índice de Proyectos

1. [Laboratorio SOC y Monitoreo de Seguridad en APIs SIEM + IDS](#-1-laboratorio-soc-y-monitoreo-de-seguridad-en-apis-siem--ids)
2. [Próximos Laboratorios](#-próximos-laboratorios-en-desarrollo)

---

## 🧪 1. Laboratorio SOC y Monitoreo de Seguridad en APIs - SIEM + IDS

> **Estado actual:** 🚧 Infraestructura desplegada. Ejecutando escenarios de ataque controlados y documentando evidencias.

Este proyecto simula un entorno empresarial híbrido (equipos físicos y virtualizados), diseñado para detectar intrusiones en la red, monitorear endpoints y proteger aplicaciones backend mediante visibilidad centralizada.

### 🏗️ Arquitectura del Entorno

- **Red Local LAN / Wi-Fi:** Interconexión entre el host de virtualización y los endpoints monitoreados.

- **PC Físico 1 - Host de Virtualización:**

  - **VM 1 - Kali Linux - Atacante:** Ejecución de pruebas de intrusión, escaneo de red y ataques controlados a la API para validar las reglas de detección.
  - **VM 2 - Ubuntu Server Servidor Central:** Aloja una API desarrollada con Spring Boot - Docker, considerada un activo crítico. Su tráfico es inspeccionado mediante Suricata IDS y su infraestructura es monitoreada mediante Wazuh SIEM Docker, con un Dashboard centralizado.

- **PC Físico 2 (Endpoint - Linux):**



  - Equipo cliente con el agente Wazuh instalado, encargado de recolectar telemetría del sistema, registrar eventos de autenticación y supervisar la integridad de archivos -FIM.

### 📋 Progreso de Implementación y Pruebas

- [x] Diseño de arquitectura de red híbrida y segmentación de máquinas virtuales.

**Evidencia:**

![Arquitectura de red](resources/diagramaciber.png)

**Evidencia Java:**

![Arquitectura de Java](resources/diagramacomponenteApi.png)

**Código fuente de la API:**

Puedes consultar el desarrollo de la API en el siguiente repositorio: 
[🔗 API REST con Spring Boot](https://github.com/BreinnerBenitez/educativa)

**Evidencia VMkali conexion entre maquina host :**

![Arquitectura de Java](resources/configuracionVMkali.png)


- [ ] Despliegue de Wazuh SIEM y API Spring Boot mediante contenedores Docker.
- [ ] Configuración de Suricata IDS para inspección del tráfico de red.
- [ ] Integración de logs desde el endpoint físico hacia el servidor central (puertos `1514/1515 TCP`).
- [ ] Ejecución de pruebas de escaneo y fuerza bruta desde Kali Linux *(En curso)*.
- [ ] Captura y documentación de alertas correlacionadas en el Dashboard de Wazuh.

---

## 🚀 Próximos Laboratorios En Desarrollo

### 🔐 Endurecimiento de APIs REST AppSec

Implementación de mecanismos de seguridad para aplicaciones backend desarrolladas con Spring Boot:

- Autenticación y autorización robusta.
- Implementación de Rate Limiting.
- Identificación y mitigación de vulnerabilidades del OWASP API Security Top 10.
- Validación de entradas y protección de endpoints.
- Gestión segura de credenciales y secretos.

### 🔎 Análisis Forense y Respuesta a Incidentes

- Documentación de procedimientos de respuesta ante incidentes.
- Creación de playbooks de seguridad.
- Análisis de logs y eventos ante compromisos simulados.
- Identificación de indicadores de compromiso (IoC).
- Elaboración de informes técnicos con evidencias y recomendaciones.

---

## 🛠️ Tecnologías y Herramientas

- **Sistemas operativos:** Kali Linux, Ubuntu Server, Windows.
- **Seguridad:** Wazuh SIEM, Suricata IDS.
- **Desarrollo backend:** Java, Spring Boot, APIs REST.
- **Contenedores:** Docker.
- **Monitoreo:** Análisis de logs, alertas de seguridad e integridad de archivos (FIM).

---

*Este portafolio documenta mi proceso de aprendizaje práctico en ciberseguridad, mediante laboratorios controlados, implementación de herramientas y documentación técnica.*
