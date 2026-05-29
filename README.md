# NOC Toolkit — Diagnóstico HFC & FTTO/GPON

Herramienta de diagnóstico profesional para técnicos NOC que trabajan con redes HFC (DOCSIS) y FTTO/GPON (Fibra Óptica). Una sola página HTML, sin dependencias de servidor, lista para usar desde cualquier navegador.

## Tecnologías Soportadas

### 📡 HFC DOCSIS — CMTS CASA C100G
- Generación automática de comandos según MAC, interfaz US/DS y canal QAM
- Parser de salidas: `show cable modem verbose`, `show interface qam stat`, `show controller qam`
- Gráficos históricos: SNR, RX/TX Power, Timing Offset, Throughput, Utilización QAM, Clientes
- Base de datos local (localStorage) de cable módems con sesiones históricas

### 💡 FTTO / GPON — Equipos soportados

#### OLTs (Planta):
| OLT | Protocolo | Acceso |
|-----|-----------|--------|
| 🔵 Huawei GPON OLT | telnet + IP | NOC_CLARO / Telmex_123 |
| 🟢 ZTE GPON C600 | ssh + IP | Clave Hendrix |
| 🔴 Alcatel OLT | ssh + IP | G3st10n# |
| 🟡 Nokia OLT | ssh + IP | Clave Hendrix |
| 🟢 ZTE P2P C600 | ssh + IP | Clave Hendrix |
| 🔵 Huawei P2P OLT | telnet + IP | NOC_CLARO / Telmex_123 |
| 🔵 Metro Ethernet Huawei (NGW) | ssh | gestion |
| 🌐 Metro Ethernet Cisco (ASR A9K) | ssh | gestion |

#### Routers / CPE (Cliente):
| Router | Tipo | Acceso |
|--------|------|--------|
| 🔵 Huawei MA5675 | WEB | telecomadmin |
| 🔵 Huawei EG8245WS/W5 | WEB | admin@claro |
| 🔵 Huawei HG8010H | WEB | telecomadmin |
| 🟢 ZTE F680 | WEB | admin@claro |
| 🟢 ZTE F660 | WEB | admin |
| 🟠 Gaoke N-NF / MG600N | CLI | admin / admin@claro |
| 🟠 Gaoke W / MG600W | CLI | admin / admin@claro |
| 🌐 Cisco (FTTO) | CLI | gestion |
| 🔵 Huawei AR | CLI | gestion |
| 🟣 Juniper | CLI | gestion |
| 🔵 Huawei IAD | CLI | root |

## Características

- **100% Frontend** — Un solo archivo `index.html`, sin backend, sin instalación
- **Generación automática de comandos** — Ingresa los parámetros del cliente, los comandos se generan con los valores reales
- **Click para copiar** — Cualquier comando se copia con un click
- **Historial local** — Los clientes y sus mediciones se guardan en `localStorage`
- **Parser de potencias dBm** — Detecta automáticamente valores Rx/Tx de salidas de OLT (Huawei, ZTE, Nokia)
- **Gráficos de tendencia** — Potencias ONT Rx y OLT Rx a lo largo del tiempo
- **Validaciones PE** — Comandos para validar en Planta Externa (NGW Huawei + ASR Cisco), para FTTX y HFC
- **Guía de credenciales** — Tabla completa de usuarios y contraseñas por equipo
- **Navegación web para routers** — Rutas exactas dentro de la interfaz web de cada router

## Uso

### Abrir directamente
```bash
# Simplemente abre index.html en tu navegador
start index.html   # Windows
open index.html    # macOS
xdg-open index.html  # Linux
```

### Servir localmente (opcional)
```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

## Flujo de Diagnóstico FTTO

1. **Seleccionar pestaña FTTO/GPON**
2. **Ingresar datos del cliente**: Enlace, Serial ONT, Rack/Slot/Puerto/ONU, Service Port, VLAN, IP WAN
3. **Seleccionar tipo de OLT** y tipo de Router/CPE
4. Los **comandos se generan automáticamente** — click para copiar y ejecutar en la OLT
5. **Pegar salida de potencias** (ej: `display ont optical-info`) para registrar dBm
6. Los **gráficos de potencia** se actualizan con cada medición registrada
7. Usar sección **Validaciones PE** para verificar routing en planta externa

## Estructura del Proyecto

```
ANALIZADOR/
└── index.html    # Aplicación completa (HFC + FTTO), sin dependencias locales
└── README.md     # Esta documentación
└── .gitignore
```

## Dependencias CDN

- [Chart.js 4.4.1](https://cdn.jsdelivr.net/npm/chart.js@4.4.1/) — Gráficos
- [Day.js 1.11.10](https://cdn.jsdelivr.net/npm/dayjs@1.11.10/) — Timestamps
- [Inter Font (Google Fonts)](https://fonts.googleapis.com/) — Tipografía

---

Desarrollado como toolkit de diagnóstico NOC para redes HFC y FTTO/GPON.
