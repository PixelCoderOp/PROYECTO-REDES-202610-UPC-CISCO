Diseño e Implementación de Infraestructura de Red Empresarial Multi-Sede

Proyecto final del curso de Redes y Comunicaciones de Datos (2026-I) enfocado en el rediseño, segmentación, enrutamiento, seguridad y dimensionamiento de una red corporativa distribuida para una organización con operaciones en Lima (Sede Principal) y las sucursales de Ica, La Libertad, Huánuco y Puno, simulado íntegramente en Cisco Packet Tracer.

Objetivo del Proyecto

Resolver problemas de duplicación de direcciones IP, falta de segmentación y baja escalabilidad mediante una arquitectura jerárquica diseñada con proyección de crecimiento a 10 años, garantizando disponibilidad, seguridad perimetral/interna y continuidad operativa.

Mi Contribución en el Proyecto

Proyecto desarrollado en equipo donde estuve a cargo de:
• Segmentación y Conmutación (Sucursal Puno): Creación de VLANs departamentales, asignación de puertos y configuración de enlaces troncales en los switches de la sede Puno.
• Enrutamiento Dinámico y Conectividad Inter-Sede: Implementación y verificación de OSPF (Área 0) y enlaces WAN para garantizar la comunicación extremo a extremo entre todas las sedes.
• Servicios de Red (Sucursal Puno): Despliegue y configuración de servidores DHCP, DNS, Web (HTTP), FTP y Correo (SMTP/POP3) operativos para la sede Puno y accesibles desde otras sucursales.
• Políticas de Seguridad (Sucursal Puno): Configuración de Listas de Control de Acceso (ACL Extendidas) para restringir el acceso de la VLAN WiFi Clientes hacia la VLAN Servidores (puertos FTP 20/21 y SSH 22), así como bloquear la comunicación directa hacia las redes internas de Administración y Marketing.

Arquitectura y Tecnologías Implementadas


1. Direccionamiento IP Jerárquico (FLSM + VLSM)

• Red Base Corporativa: 10.195.0.0/16 segmentada mediante FLSM para filiales internacionales (10.195.32.0/19 asignado a Perú) y posteriormente subdividida en bloques /22 por sede y enlaces WAN:
	• Sede Principal Lima: 10.195.40.0/22
	• Sucursal Ica: 10.195.44.0/22
	• Sucursal La Libertad: 10.195.48.0/22
	• Sucursal Huánuco: 10.195.52.0/22
	• Sucursal Puno: 10.195.56.0/22
	• Enlaces WAN: 10.195.36.0/22
• Subredes Departamentales (VLSM): Cálculo de máscaras variables según densidad de hosts y sobredimensionamiento proyectado por área.

2. Conmutación (Switching) y Segmentación Lógica

• VLANs Departamentales: Segmentación de tráfico para Ventas, Administración, Finanzas, Marketing, Logística, Servidores, WiFi Ejecutivos, WiFi Clientes y VLAN Nativa/Gestión (VLAN 99).
• Enlaces Troncales (802.1Q) entre switches de acceso (Cisco 2960) y switches multicapa de distribución/core (Cisco 3650).
• Enrutamiento Inter-VLAN: Implementado mediante interfaces virtuales conmutadas (SVI) en switches multicapa de cada sede.

3. Conectividad WAN y Enrutamiento

• Enlaces Seriales WAN: Interconexión entre la sede central de Lima, sucursales e ISPs con encapsulamiento PPP y autenticación CHAP / PAP.
• Enrutamiento Dinámico: Implementación de OSPF (Área 0) con redistribución de rutas estáticas y propagación de ruta por defecto (default-information originate) hacia los proveedores de internet.
• Enrutamiento Estático: Rutas por defecto y sumarizadas en el núcleo de los ISPs simulados.

4. Servicios de Red e Inalámbricos

• DHCP: Pools configurados por VLAN para asignación automática de direcciones IP, gateways y DNS.
• DNS: Resolución de nombres internos y corporativos mediante registros tipo A.
• Web (HTTP/HTTPS), FTP y Correo (SMTP/POP3): Servidores dedicados por sede para transferencia de archivos, portales internos y mensajería inter-sede.
• Redes Wireless: Puntos de acceso con seguridad WPA2-PSK (AES) diferenciados para ejecutivos e invitados.

5. Seguridad de Red (Hardening & ACLs)

• Administración Remota Segura: Configuración de SSHv2 con cifrado RSA de 1024 bits y autenticación local en routers y switches core, deshabilitando Telnet.
• Listas de Control de Acceso (ACL Extendidas):
	• Aislamiento de la red WiFi Clientes bloqueando el acceso hacia la VLAN Servidores, Administración y Finanzas.
	• Restricción de acceso administrativo SSH (puerto 22) hacia los switches core desde segmentos no autorizados.
	• Filtrado de tráfico HTTP/HTTPS y FTP según políticas internas por departamento.

6. Dimensionamiento Técnico-Económico y Cloud Backup

• Selección de equipamiento empresarial Cisco Catalyst (9500, 9300L, 9200L, 9130AXi), routers ISR 4451-X y firewalls Firepower 2130.
• Evaluación comparativa de proveedores nube (AWS, Azure, GCP, OCI) seleccionando Oracle Cloud Infrastructure (OCI) para respaldos centralizados por eficiencia de costos de transferencia (egress).

<img width="1199" height="520" alt="image" src="https://github.com/user-attachments/assets/febc1dde-f5c0-4f0e-ba81-4423534b9b90" />


Estructura del Repositorio

• TF-A1ASI0640-2610-G5.pka: Archivo de simulación completo en Cisco Packet Tracer (topología WAN + 5 sedes LAN).
• TF-A1ASI0640-2610-G5.xlsx: Hoja de cálculo con el esquema de direccionamiento FLSM y VLSM detallado por sede y VLAN.
