# 🧾 Plan de Auditoría TI — Caso Práctico DevIA360

## 📘 Contexto General

**DevIA360** es una empresa de soluciones tecnológicas que utiliza el proyecto [Chef_Vagrant_Wp](https://github.com/OscarJimenezFlores/Chef_Vagrant_Wp.git) para automatizar el despliegue de entornos **WordPress** mediante **Vagrant** y **Chef**.  
El entorno se compone de tres máquinas virtuales (VMs):

- `database`: instala MySQL.  
- `wordpress`: instala Apache y WordPress.  
- `proxy`: instala Nginx como punto de entrada.  

El sistema busca agilizar operaciones y garantizar entornos homogéneos, aunque se detectaron posibles **riesgos de seguridad y control** durante su implementación.

---

## 🎯 Objetivo del Examen

Desarrollar un **Plan de Auditoría de Tecnologías de la Información** para evaluar la **seguridad, eficiencia y cumplimiento** del despliegue automatizado de DevIA360.

### Actividades a realizar

1. Clonar el repositorio y desplegar el entorno con **Vagrant y Chef**.  
2. Tomar capturas del proceso y del funcionamiento final.  
3. Revisar el código fuente y documentar evidencias técnicas (archivos, comandos, configuraciones).  
4. Identificar **5 riesgos críticos** asociados a seguridad, configuración y operación.  
5. Elaborar la **Matriz de Riesgos TI** con los campos:
   - Riesgo identificado  
   - Causa específica (referencia a evidencia técnica)  
   - Nivel de riesgo (alto, medio, bajo)  
   - Probabilidad de ocurrencia (%)  
   - Controles existentes y propuestos  

---

## 🧩 Análisis Técnico del Entorno

El proyecto define su arquitectura mediante un `Vagrantfile` y recetas Chef (`cookbooks/`):

- La red está configurada por defecto en **192.168.56.0/24**.
- Las VMs se levantan con `vagrant up` usando Ubuntu 20.04 o CentOS 8.
- Los scripts de Chef automatizan la instalación de:
  - Apache / WordPress  
  - MySQL (con usuarios y contraseñas predefinidas)  
  - Nginx (proxy reverso)

### Archivos clave

| Tipo | Archivo | Descripción |
|------|----------|-------------|
| Infraestructura | `Vagrantfile` | Define las VMs y puertos de red |
| Configuración | `.env` | Contiene IPs y credenciales |
| Base de datos | `cookbooks/database/` | Recetas de instalación MySQL |
| Aplicación | `cookbooks/wordpress/` | Instalación de Apache y WordPress |
| Proxy | `cookbooks/proxy/` | Configuración de Nginx |

---

## ⚠️ Riesgos Críticos Detectados

| # | Riesgo | Causa Técnica | Nivel | Probabilidad | Control Propuesto |
|---|--------|----------------|--------|---------------|-------------------|
| 1 | **Exposición de credenciales** | Variables en texto plano dentro de `cookbooks` o `.env`. | Alto | 80% | Uso de *chef-vault* o data bags cifrados. |
| 2 | **Puertos y redes inseguras** | `Vagrantfile` usa redes públicas sin restricción. | Alto | 70% | Red *host-only*, firewall interno y NAT seguro. |
| 3 | **Ausencia de auditoría/logging** | No hay registros de seguridad en Apache/MySQL/WordPress. | Alto | 90% | Centralizar logs (syslog o SIEM). |
| 4 | **Software desactualizado** | Versiones antiguas de Apache/MySQL/WordPress. | Medio | 60% | Política de parches y escaneo de CVEs. |
| 5 | **Falta de separación dev/test/prod** | Mismo entorno para todas las etapas. | Alto | 50% | Separar entornos con redes y accesos propios. |

---

## 🛠️ Recomendaciones Técnicas

- **Gestión de secretos segura:** implementar `chef-vault` o herramientas como *HashiCorp Vault*.  
- **Seguridad de red:** limitar la exposición de puertos y usar redes privadas.  
- **Monitoreo y logging:** activar auditorías en Apache, MySQL y WordPress.  
- **Gestión de actualizaciones:** mantener versiones estables y parches automáticos.  
- **Segregación de entornos:** definir ambientes de desarrollo, pruebas y producción con configuraciones aisladas.  

---

## 📑 Evidencias Técnicas (Anexos)

| Anexo | Descripción |
|-------|--------------|
| **1** | Matriz de riesgos TI |
| **2** | Fragmentos de código Chef con credenciales |
| **3** | Configuración insegura en `Vagrantfile` |
| **4** | Logs ausentes en servicios |
| **5** | Versiones obsoletas detectadas |
| **6** | Falta de separación de entornos |
| **7** | Normativa ISO/IEC 27001 aplicable |
| **8** | Instrumentos de evidencia (checklist, entrevistas) |
| **9** | Matriz de trazabilidad Objetivo-Procedimiento-Evidencia |
| **10** | Cronograma detallado de actividades |

---

## 🕒 Cronograma General

| Etapa | Fecha Inicio | Fecha Fin |
|--------|---------------|-----------|
| Planificación | 01/06/2025 | 05/06/2025 |
| Ejecución | 06/06/2025 | 20/06/2025 |
| Informe Final | 21/06/2025 | 30/06/2025 |

---

## 📚 Normas y Criterios de Auditoría

- **ISO/IEC 27001:2022** – Controles A.8.31, A.12.4, A.14.2.  
- **ISO/IEC 20000-1**, **COBIT**, **ITIL 4**.  
- Políticas internas de DevIA360.  
- Ley peruana de Protección de Datos Personales (Ley N° 29733).

---

## 👥 Comisión Auditora (Ejemplo)

| Cargo | Integrante | Especialidad |
|--------|-------------|--------------|
| Supervisor | Aarón Paco Ramos | Auditoría de Sistemas |
| Jefe de Comisión | Luigui Nina Vargas | Seguridad Informática |
| Integrante 1 | Edgard Cambe Torres | Infraestructura TI |
| Integrante 2 | Edward Apaza Mamani | DevOps y Automatización |

---

## 📄 Resultado Esperado

- **Plan de Auditoría TI** en PDF con sustento técnico.  
- **Repositorio GitHub** `AS_U3_EXAMEN_PRACTICO` con:
  - Carpeta `/evidencias/` (capturas y fragmentos de código)  
  - Archivo `README.md` (este documento)  
  - Archivo `Plan_Auditoria_DevIA360.pdf`

---

## 🧠 Referencias

- ISO/IEC 27001:2022 — Seguridad de la Información  
- Chef Documentation — https://docs.chef.io/  
- Vagrant Documentation — https://developer.hashicorp.com/vagrant  
- OWASP Infrastructure as Code Security Guide  
- CVE Database — https://cve.mitre.org  

---

📍 **Autor:** Comisión Auditora DevIA360  
🗓️ **Fecha:** Octubre 2025  
🏫 **Curso:** Auditoría de Sistemas — Examen Práctico U3
