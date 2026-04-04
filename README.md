# 🍽️ Kómanda — POS con KDS y Multi-Impresión

> **Case Study** · Documentación de arquitectura event-driven con resiliencia ante fallos. No contiene código fuente por razones de confidencialidad.

![Status](https://img.shields.io/badge/Status-En_Producción-brightgreen)
![Industry](https://img.shields.io/badge/Industry-Restaurantes_·_Food_Service-blue)
![Stack](https://img.shields.io/badge/Stack-React_·_Node.js_·_Socket.io_·_Redis-orange)

---

## El Problema

Los POS genéricos no resuelven las necesidades de restaurantes con alta rotación:

- **Desconexión entre ventas y producción** — cocina y barra no reciben pedidos en tiempo real
- **Impresión manual de tickets** con errores frecuentes y pérdida de comandas
- **Sin fallback** cuando falla el sistema de display de cocina
- **Imposibilidad de dividir** cuentas entre comensales de forma ágil

## La Solución

Sistema POS empresarial con arquitectura orientada a eventos, KDS multi-área en tiempo real y resiliencia operativa ante fallos.

### Alcance
- **9 módulos** · Web App on-premise (cloud-ready) · KDS con WebSocket

---

## Arquitectura Event-Driven

```mermaid
graph TB
    subgraph "💳 Punto de Venta"
        POS1["POS Terminal<br/>Caja 1"]
        POS2["POS Terminal<br/>Caja 2"]
    end

    subgraph "⚡ Event Bus"
        BUS["Socket.io + Redis<br/>Event Router"]
        ROUTER["Router de<br/>Productos"]
    end

    subgraph "🖥️ Kitchen Display System"
        KDS_C["KDS Cocina<br/>🍔 Comida"]
        KDS_B["KDS Barra<br/>☕ Bebidas"]
    end

    subgraph "🖨️ Print Queue"
        QUEUE["Cola de Impresión<br/>con Reintentos"]
        P1["🧾 Ticket<br/>Cliente"]
        P2["📋 Comanda<br/>Cocina"]
        P3["🏷️ Etiqueta<br/>Adhesiva"]
    end

    POS1 -->|"Evento:<br/>NUEVO_PEDIDO"| BUS
    POS2 -->|"Evento:<br/>NUEVO_PEDIDO"| BUS
    BUS --> ROUTER

    ROUTER -->|"Café, Jugos"| KDS_B
    ROUTER -->|"Comida"| KDS_C

    BUS --> QUEUE
    QUEUE --> P1
    QUEUE --> P2
    QUEUE --> P3

    style POS1 fill:#1e293b,stroke:#f97316,color:#f1f5f9
    style POS2 fill:#1e293b,stroke:#f97316,color:#f1f5f9
    style BUS fill:#7c3aed,stroke:#a855f7,color:#f1f5f9
    style ROUTER fill:#7c3aed,stroke:#a855f7,color:#f1f5f9
    style KDS_C fill:#334155,stroke:#22c55e,color:#f1f5f9
    style KDS_B fill:#334155,stroke:#38bdf8,color:#f1f5f9
    style QUEUE fill:#44403c,stroke:#eab308,color:#f1f5f9
```

---

## Sistema de Resiliencia

```mermaid
flowchart TD
    A["🛒 Pedido entra<br/>en POS"] --> B["📡 Evento emitido<br/>via WebSocket"]
    B --> C{"🖥️ KDS<br/>responde?"}
    C -->|"✅ Sí"| D["Mostrar en<br/>pantalla"]
    C -->|"❌ No (2 heartbeats)"| E["⚠️ Fallback<br/>activado"]
    E --> F["🖨️ Imprimir<br/>automáticamente"]
    D --> G["👨‍🍳 Preparar pedido"]
    F --> G
    F --> H{"🖨️ Impresora<br/>responde?"}
    H -->|"✅ Sí"| G
    H -->|"❌ No"| I["🔄 Reintento<br/>cada 5s (max 3)"]
    I -->|"Éxito"| G
    I -->|"Fallo"| J["🔴 Alerta visual<br/>en POS"]

    style A fill:#1e293b,stroke:#38bdf8,color:#f1f5f9
    style D fill:#22c55e,stroke:#16a34a,color:#fff
    style E fill:#eab308,stroke:#ca8a04,color:#000
    style F fill:#334155,stroke:#f97316,color:#f1f5f9
    style G fill:#22c55e,stroke:#16a34a,color:#fff
    style J fill:#ef4444,stroke:#dc2626,color:#fff
```

**Resultado:** Cero interrupciones operativas. El restaurante nunca deja de funcionar por un fallo técnico.

---

## Decisiones Arquitectónicas Clave

### 1. Fallback Automático KDS → Impresora

Sistema de heartbeat que monitorea la conexión WebSocket del KDS cada 3 segundos. Si el KDS no responde en 2 heartbeats consecutivos, el sistema automáticamente rutea las comandas a la impresora.

### 2. Multi-Impresión Sincronizada

Un solo evento de pedido dispara múltiples jobs de impresión en paralelo. Cada impresora tiene su formato y contenido específico (tickets ESC/POS con diferentes anchos: 58mm, 80mm).

### 3. Ruteo Automático por Área de Producción

```mermaid
graph LR
    ORDER["🛒 Pedido<br/>Hamburguesa + Café<br/>+ Agua fresca"] --> SPLIT{"Router de<br/>Productos"}
    SPLIT -->|"Hamburguesa"| COCINA["🍔 KDS Cocina"]
    SPLIT -->|"Café + Agua"| BARRA["☕ KDS Barra"]

    COCINA --> TIMER1["⏱️ Timer: 12min"]
    BARRA --> TIMER2["⏱️ Timer: 3min"]

    style ORDER fill:#1e293b,stroke:#38bdf8,color:#f1f5f9
    style COCINA fill:#334155,stroke:#f97316,color:#f1f5f9
    style BARRA fill:#334155,stroke:#38bdf8,color:#f1f5f9
    style TIMER1 fill:#44403c,stroke:#eab308,color:#f1f5f9
    style TIMER2 fill:#44403c,stroke:#22c55e,color:#f1f5f9
```

### 4. División de Cuenta por Comensales

El pedido se divide en N subcuentas durante o después del consumo. Cada subcuenta genera su propio ticket y puede pagarse con método diferente.

---

## Diseño UX/UI

### Principios para Alta Rotación
- 👆 **Interfaz táctil** — botones grandes, zonas de toque amplias
- 🚦 **Colores funcionales** por estado (R/A/V) — lectura instantánea
- 🤚 **Operación con una mano** durante el rush
- 🌙 **Dark theme** para uso prolongado
- ⚡ **< 5 taps** por venta completa

---

## Impacto de Negocio

| Métrica | Resultado |
|---------|-----------|
| Interrupciones por fallo técnico | Cero — fallback automático |
| Tiempo de pedido a cocina | < 1 segundo (WebSocket) |
| Tickets perdidos | Cero — cola con reintentos |
| Control de caja | Turnos, arqueo y auditoría completa |

---

## Lecciones Aprendidas

1. **La resiliencia es el feature #1 de un POS:** Cada segundo de downtime es dinero perdido.
2. **Las impresoras térmicas son un mundo aparte:** ESC/POS es un protocolo de los 80s. La abstracción con un driver unificado fue clave.
3. **El sonido importa:** El KDS de cocina necesita un sonido diferente al de barra.

---

## Autor

**Carlos Clemente Olivares**
Senior Software Engineer | IT/OT Integration Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Clemente-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/carlosclemente-qbs/)
