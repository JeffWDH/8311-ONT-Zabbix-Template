# Zabbix Template for 8311 Community Firmware ONTs

This Zabbix template is designed to monitor **Optical Network Terminals (ONTs)** running the **8311 community firmware**.

---

## Compatibility

* **Zabbix Version:** Tested on Zabbix 7.4.
* **Firmware Requirement:** Requires **v2.8.1** of the community firmware or newer. (Tested with v2.8.2).

---

## Monitored Data

The template collects the following key metrics from the ONT:

* **CPU1 Temperature**
* **CPU2 Temperature**
* **Module Voltage**
* **Optic Temperature**
* **PLOAM State**
* **RX Power**
* **TX Bias**
* **TX Power**

---

## Configuration

To set up monitoring, follow these steps:

1.  **Import** the Zabbix template file.
2.  **Link** the template to your target host.
3.  In the host configuration, create a **Host Macro** named `{$8311_ONT_IP}`.
    * Set the value of this macro to the **IP address** of your ONT.
    * *Note: If this macro is skipped, the template will default to using `192.168.11.1`.*

---
