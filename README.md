# 🛡️ Lab 2: Análisis Forense de Red y Triaje de Incidente (IcedID Malware)

## 📌 Resumen Ejecutivo
Se realizó la investigación forense de un tráfico de red capturado (`.pcap`) tras la detección de un evento sospechoso originado por una campaña de descarga de malware (IcedID / Bokbot). Mediante el uso de **Wireshark** y **PowerShell**, se aisló la dirección IP comprometida, se identificó el vector de entrega por HTTP, se extrajo la muestra maliciosa y se generó el hash cryptographic SHA256 para su correlación con inteligencia de amenazas.

---

## 🎯 Objetivos del Laboratorio
* **Identificación del Host:** Determinar la IP y dirección MAC del dispositivo infectado dentro de la red.
* **Análisis de Tráfico HTTP/DNS:** Rastrear los dominios e IPs externas involucradas en el vector de descarga.
* **Extracción de Artefactos:** Aislar el archivo ejecutable/payload entregado por el servidor C2.
* **Generación de IOCs:** Documentar Indicadores de Compromiso para contención y bloqueo en Firewalls/SIEM.

---

## 🔍 Hallazgos y Análisis Técnico

### 1. Datos del Host Infectado (Victim Machine)
* **IP Origen:** `10.1.18.101`
* **MAC Address:** `00:08:02:1c:47:ae` (Hewlett Packard)

### 2. Vector de Ataque y Servidor Malicioso
* **URL de Descarga:** `http://qsertopinajil.com/`
* **Dominio Consultado:** `qsertopinajil.com`
* **IP Destino (Atacante/C2):** `168.100.11.226`

![Solicitud HTTP en Wireshark](Cap1.png)

### 3. Artefacto Extraído y Hash SHA256
A través de la inspección de objetos HTTP en Wireshark, se aisló un archivo comprimido entregado por el servidor externo.

![Exportación del objeto malicioso](Cap2.png)

Cálculo del Hash SHA256 para validación de IOCs:

![Generación del Hash SHA256 en PowerShell](Cap3.png)

### 3. Artefacto Extraído y Hash SHA256
A través de la inspección de objetos HTTP en Wireshark, se aisló un archivo comprimido entregado por el servidor externo.

| Propiedad | Valor |
| :--- | :--- |
| **Nombre del Objeto** | `payload_sample.gzip` |
| **Tipo de Contenido** | `application/gzip` |
| **Tamaño** | 1376 KB |
| **Hash SHA256** | `40A5055E4095E65D0DAEC0085DCC769BAE623E31AD514D767BB4A9EE03D5D894` |
| **Veredicto** | Malware / IcedID (Bokbot) Loader |

---

## 🚨 Recomendaciones de Mitigación (SOC Playbook)
1. **Contención Primaria:** Aislar el host `10.1.18.101` de la red local para evitar movimientos laterales.
2. **Bloqueo Perimetral:** Agregar la IP `168.100.11.226` y el dominio `qsertopinajil.com` a las listas negras del Firewall / DNS Sinkhole.
3. **Reglas EDR / Antivirus:** Cargar el Hash SHA256 en la consola EDR corporativa para realizar un escaneo global y bloquear la ejecución del binario en otros endpoints.

---

## 🛠️ Herramientas Utilizadas
* **Wireshark:** Inspección profunda de paquetes, análisis de tráfico HTTP/DNS y exportación de objetos.
* **PowerShell:** Cálculo criptográfico de hash (`Get-FileHash`).
* **Threat Intelligence:** Identificación y clasificación de IOCs.
