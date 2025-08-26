
# 📘 Documentación Técnica: Configuración de Red en Cisco Packet Tracer

**Topología implementada con dispositivos:**

-   Switch Cisco 2950
    
-   Router Cisco 1841
    
-   Conexiones FastEthernet y Serial
    
-   Configuración de VLANs, Subinterfaces y Rutas Estáticas
    

----------

## 🔹 1. Configuración del Switch 1

### 1.1 Acceso al Modo de Configuración

```bash
Switch> enable
Switch# configure terminal

```

----------

### 1.2 Creación de VLANs

```bash
Switch(config)# vlan 10
Switch(config-vlan)# name Medico_General
Switch(config-vlan)# exit

Switch(config)# vlan 20
Switch(config-vlan)# name Enfermeria
Switch(config-vlan)# exit

```

----------

### 1.3 Asignación de Puertos a VLANs

```bash
Switch(config)# interface f0/5
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit

Switch(config)# interface f0/4
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit

Switch(config)# interface f0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit

Switch(config)# interface f0/3
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit

```

----------

### 1.4 Configurar Puerto Trunk (conexión al router)

```bash
Switch(config)# interface f0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit

```

----------

### 1.5 Verificación de VLANs

```bash
Switch# show vlan brief
Switch# show interfaces trunk

```

**Resultado esperado:**

-   `Fa0/4` y `Fa0/5`: VLAN 10 `Medico_General`
    
-   `Fa0/2` y `Fa0/3`: VLAN 20 `Enfermeria`
    
-   `Fa0/1`: configurado como **trunk**
    

----------

## 🔹 2. Configuración del Router 1 (Router-on-a-Stick)

### 2.1 Crear Subinterfaces para Inter-VLAN Routing

```bash
Router> enable
Router# config terminal

Router(config)# interface f0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 172.16.0.1 255.255.255.128
Router(config-subif)# no shutdown
Router(config-subif)# exit

Router(config)# interface f0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 172.16.0.129 255.255.255.192
Router(config-subif)# no shutdown
Router(config-subif)# exit

```

----------

### 2.2 Configurar Interfaz Serial (enlace a otro router)

```bash
Router(config)# interface s0/1/0
Router(config-if)# ip address 172.16.1.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit

```

----------

### 2.3 Configurar Ruta Estática (si aplica)

```bash
Router(config)# ip route 172.16.0.0 255.255.255.128 s0/1/0

```

----------

### 2.4 Verificación en Router 1

```bash
show ip interface brief
show running-config

```

----------

## 🔹 3. Configuración del Router 0

### 3.1 Asignación de IPs

#### FastEthernet0/0

```bash
interface FastEthernet0/0
ip address 172.16.0.193 255.255.255.224
no shutdown
exit

```

#### Interfaces Seriales

```bash
interface Serial0/1/0
ip address 172.16.1.1 255.255.255.252
no shutdown
exit

interface Serial0/1/1
ip address 172.16.1.5 255.255.255.252
no shutdown
exit

```

----------

### 3.2 Configuración de Rutas Estáticas

```bash
ip route 172.16.0.0 255.255.255.128 s0/1/0
ip route 172.16.0.128 255.255.255.192 s0/1/0
ip route 172.16.0.224 255.255.255.224 s0/1/1

```

----------

### 3.3 Verificación

```bash
show ip route

```

**Salida esperada:**

```plaintext
C 172.16.0.192/27 FastEthernet0/0
S 172.16.0.0/25     Serial0/1/0
S 172.16.0.128/26   Serial0/1/0
S 172.16.0.224/27   Serial0/1/1
C 172.16.1.0/30     Serial0/1/0
C 172.16.1.4/30     Serial0/1/1

```

----------

## 🔹 4. Configuración del Router 2

### 4.1 Interfaces

#### FastEthernet0/0

```bash
interface FastEthernet0/0
ip address 172.16.0.225 255.255.255.224
no shutdown

```

> IP válida dentro del rango `.225` a `.254` en la subred `/27`.

#### Serial0/1/0

```bash
interface Serial0/1/0
ip address 172.16.1.6 255.255.255.252
no shutdown

```

----------

### 4.2 Rutas Estáticas

```bash
ip route 172.16.0.192 255.255.255.224 s0/1/0
ip route 172.16.0.0 255.255.255.128 s0/1/0
ip route 172.16.0.128 255.255.255.192 s0/1/0

```

----------

## 🔹 5. Guardar Configuración

```bash
Switch# write memory
Router# write memory

```

----------

## 🔹 6. Comprobación de Conectividad

```bash
ping 172.16.1.5
ping 172.16.0.193

```
