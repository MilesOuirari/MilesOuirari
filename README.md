<div align="center">

# Selim Ouirari

### Senior Embedded & IoT Engineer
**From Silicon to Cloud** &nbsp;·&nbsp; Heidelberg, Germany 🇩🇪 &nbsp;·&nbsp; DE / EN / FR

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/selim-ouirari)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:selim.ouirari@email.com)

</div>

---

## Tech Stack

**Languages & Build**

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++17%2F20-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white)

**Embedded Linux & RTOS**

![Yocto](https://img.shields.io/badge/Yocto-4E9BCD?style=flat)
![RT--PREEMPT](https://img.shields.io/badge/RT--PREEMPT-FF6600?style=flat)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-00ADD8?style=flat)
![Linux Kernel](https://img.shields.io/badge/Linux_Kernel-FCC624?style=flat&logo=linux&logoColor=black)

**Industrial Protocols**

![EtherCAT](https://img.shields.io/badge/EtherCAT-FF0000?style=flat)
![Modbus](https://img.shields.io/badge/Modbus_RTU%2FTCP-grey?style=flat)
![MQTT](https://img.shields.io/badge/MQTT_TLS-660066?style=flat)
![CANopen](https://img.shields.io/badge/CANopen-003366?style=flat)
![PROFINET](https://img.shields.io/badge/PROFINET-CC0000?style=flat)
![OPC--UA](https://img.shields.io/badge/OPC--UA-0078D4?style=flat)

**Hardware Platforms**

![ARM Cortex](https://img.shields.io/badge/ARM_Cortex--A%2FM-0091BD?style=flat)
![TI AM335x](https://img.shields.io/badge/TI_AM335x-C1121F?style=flat)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)

**DevOps & Security**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![MISRA C++](https://img.shields.io/badge/MISRA_C++-222222?style=flat)
![ISO 26262](https://img.shields.io/badge/ISO_26262-005A9C?style=flat)

---

## Architecture

Five years of building systems that span every layer — from device registers to cloud brokers.

```mermaid
graph TD
    subgraph CLOUD ["☁ Cloud / Broker"]
        C1[MQTT Broker<br/>TLS · bidirectional]
    end

    subgraph APP ["⚙ Application Layer"]
        A1[Mapping Engine<br/>JSON config-driven<br/>register → topic]
        A2[Edge AI Inference<br/>TFLite INT8<br/>< 8 ms]
    end

    subgraph HAL ["🔌 HAL — Hardware Abstraction Layer"]
        H1[Modbus RTU/TCP<br/>FC 03/04/06/10]
        H2[MQTT Client<br/>libmosquitto · TLS]
        H3[EtherCAT Master<br/>DC Sync · 1 kHz]
        H4[CAN / RS485<br/>SocketCAN]
        H5[Linux Drivers<br/>I²C · SPI · PWM]
    end

    subgraph HW ["🖥 Hardware"]
        D1[ARM Cortex-A<br/>TI AM335x · Linux]
        D2[ARM Cortex-M<br/>STM32 · FreeRTOS]
        D3[Sensors & Actuators<br/>Industrial · IoT]
    end

    C1 <--> A1
    A1 <--> H1
    A1 <--> H2
    A2 --> H5
    H1 <--> D1
    H3 <--> D2
    H4 <--> D1
    H5 <--> D1
    D1 <--> D3
    D2 <--> D3
```

---

## Featured Projects

| Repository | Domain | Key Tech | Metric |
|---|---|---|---|
| [**embedded-hal-framework**](https://github.com/YOUR_USERNAME/embedded-hal-framework) | Industrial IoT Gateway | C · C++17 · Modbus · MQTT · EtherCAT · HAL | Portable across AM335x / RPi5 |
| [**realtime-linux-kit**](https://github.com/YOUR_USERNAME/realtime-linux-kit) | RT Linux | Kernel Modules · RT-PREEMPT · Yocto | 80 µs → 10 µs latency |
| [**ethercat-motion-controller**](https://github.com/YOUR_USERNAME/ethercat-motion-controller) | Robotics | C++17 · SOEM · DC Sync · PID | 1 kHz deterministic loop |
| [**edge-thermal-ai**](https://github.com/YOUR_USERNAME/edge-thermal-ai) | Edge AI | TFLite INT8 · Linux Driver · Yocto | < 8 ms inference · < 1 ms loop |

---

## Expertise at a Glance

```
Embedded Linux    ████████████████████  Yocto · RT-PREEMPT · BSP · Device Drivers
HAL & Protocols   ████████████████████  Modbus · MQTT · EtherCAT · CANopen · OPC-UA
Real-Time C++     ███████████████████░  C++17/20 · SCHED_FIFO · Lock-free · MISRA
Edge AI           ████████████████░░░░  TFLite · INT8 Quantization · OpenCV
Robotics          ██████████████████░░  EtherCAT · PID · Motion Planning · UR/Fanuc
DevOps            █████████████████░░░  Yocto Layers · Docker · Jenkins · CI/CD
```

---

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=dark&hide_border=true&count_private=true)
&nbsp;&nbsp;
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact&theme=dark&hide_border=true&langs_count=6)

</div>
