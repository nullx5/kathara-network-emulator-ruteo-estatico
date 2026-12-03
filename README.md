
# Laboratorio de Redes
# 🌐Ruteo Estático con Kathara network emulator 🚀

Este proyecto implementa una infraestructura de red simulada con dos subredes locales interconectadas. Diseñado para demostrar conceptos de **enrutamiento estático**, **configuración de interfaces Linux** y **segmentación de red**.

El laboratorio implementa una topología de dos subredes locales (LAN) interconectadas mediante un enlace de transporte entre dos routers.

## 🗺️ Topología de la Red

![https://i.imgur.com/IhYGJfO.png](https://i.imgur.com/IhYGJfO.png)

La red se divide en tres segmentos lógicos:

1.  **Red A (LAN 1):** Interconecta a `pc1` con `router1`.
2.  **Red B (Transporte):** Enlace punto a punto entre `router1` y `router2`.
3.  **Red C (LAN 2):** Interconecta a `pc2` con `router2`.



## 🛠️ Tabla de Direccionamiento

| Dispositivo | Interfaz | Dirección IP | Segmento | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **pc1** | eth0 | 192.168.0.254/24 | A | 192.168.0.1 |
| **router1** | eth0 | 192.168.0.1/24 | A | - |
| **router1** | eth1 | 10.0.0.1/24 | B | - |
| **router2** | eth0 | 10.0.0.2/24 | B | - |
| **router2** | eth1 | 192.168.100.1/24 | C | - |
| **pc2** | eth0 | 192.168.100.254/24 | C | 192.168.100.1 |

## 📂 Estructura del Proyecto

```bash
.
├── lab.conf           # Definición de dominios de colisión y dispositivos
├── pc1.startup        # Configuración de interfaz y rutas de pc1
├── pc2.startup        # Configuración de interfaz y rutas de pc2
├── router1.startup    # Configuración de interfaces y ruteo estático de R1
├── router2.startup    # Configuración de interfaces y ruteo estático de router2

```
## 🚀 Instrucciones de Uso

Para ejecutar este laboratorio, sigue los pasos a continuación:

1. **Requisitos Previos:**
   * Asegúrate de tener instalado [Kathará](https://www.kathara.org/download.html) en tu sistema.
   * Clona este repositorio o navega hasta la carpeta del proyecto `lab-kathara`.

2. **Iniciar la Simulación:**
   Ejecuta el siguiente comando en tu terminal para levantar todos los nodos (routers y PCs):
   ```bash
   kathara lstart
   ```
   **Detener la Simulación**
   ```bash
   kathara lclean
   ```

   **Reiniciar simulación**
   ```bash
   kathara lrestart
   ```
## 🧪 Pruebas de Conectividad (Verificación)

Una vez que el laboratorio esté iniciado, puedes validar que el enrutamiento y el direccionamiento son correctos ejecutando los siguientes comandos en las terminales de los nodos:

### 1. Desde PC1
Verifica primero la conexión con tu puerta de enlace y luego con el host remoto:
```bash
# Ping a la interfaz local del Router 1 (Gateway)
ping -c 4 192.168.0.1

# Ping a la interfaz del Router 2 en la red de transporte
ping -c 4 10.0.0.2

# Ping extremo a extremo hacia PC2
ping -c 4 192.168.100.254
``````
 

