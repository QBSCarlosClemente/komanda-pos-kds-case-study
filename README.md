# 🍽️ Kómanda — POS con KDS y Multi-Impresión

> **Case Study** · Documentación de arquitectura y decisiones técnicas de un sistema POS event-driven con resiliencia ante fallos.

![Status](https://img.shields.io/badge/Status-En_Producción-brightgreen)
![Industry](https://img.shields.io/badge/Industry-Restaurantes_·_Food_Service-blue)
![Stack](https://img.shields.io/badge/Stack-React_·_Node.js_·_Socket.io_·_Redis-orange)

---

## El Problema

Los POS genéricos del mercado no resuelven las necesidades de restaurantes con alta rotación:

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

```
┌─────────────────┐    ┌─────────────────┐
│   POS Terminal   │    │  POS Terminal    │
│   (Caja 1)       │    │  (Caja 2)        │
└────────┬─────────┘    └────────┬─────────┘
         │   Evento: NUEVO_PEDIDO          │
    ┌────▼─────────────────────────────────▼────┐
    │          EVENT BUS (Socket.io + Redis)      │
    │                                             │
    │  ┌─────────────────────────────────────┐   │
    │  │        ROUTER DE PRODUCTOS           │   │
    │  │  Café → Barra  │  Comida → Cocina   │   │
    │  └─────────┬──────┴──────────┬─────────┘   │
    └────────────┼─────────────────┼──────────────┘
           ┌─────▼──────┐   ┌─────▼──────┐
           │  KDS BARRA  │   │ KDS COCINA  │
           │  (Monitor)  │   │  (Monitor)  │
           └─────┬───────┘   └──────┬──────┘
                 │                  │
         ┌───────▼──────────────────▼────────┐
         │     PRINT QUEUE (Cola resiliente)  │
         │  ┌────────┐ ┌────────┐ ┌────────┐│
         │  │Ticket  │ │Comanda │ │Etiqueta││
         │  │Cliente │ │Cocina  │ │Adhesiva││
         │  └────────┘ └────────┘ └────────┘│
         └───────────────────────────────────┘
                          │
                    ┌─────▼──────┐
                    │  FALLBACK  │
                    │ KDS falla →│
                    │ Auto-print │
                    └────────────┘
```

### La Cadena de Resiliencia

```
1. Pedido entra en POS
2. Evento se emite via WebSocket
3. KDS recibe → ✅ Muestra en pantalla
   KDS no responde → ⚠️ Heartbeat detecta fallo
                    → 🖨️ Imprime automáticamente
4. Cola de impresión con reintentos
   Impresora no responde → Reintento cada 5s (max 3)
                         → Alerta visual en POS
5. Cache local mantiene pedidos ante desconexión
```

---

## Decisiones Arquitectónicas Clave

### 1. Fallback Automático KDS → Impresora

**Problema:** Si el monitor de cocina falla durante el rush del mediodía, se pierden pedidos.

**Decisión:** Sistema de heartbeat que monitorea la conexión WebSocket del KDS cada 3 segundos. Si el KDS no responde en 2 heartbeats consecutivos, el sistema automáticamente rutea las comandas a la impresora de cocina.

**Resultado:** Cero interrupciones operativas. El restaurante nunca deja de funcionar por un fallo técnico.

### 2. Multi-Impresión Sincronizada

**Problema:** Un solo pedido necesita generar hasta 3 impresiones diferentes simultáneamente: ticket del cliente, comanda de cocina, etiquetas adhesivas.

**Decisión:** Un solo evento de pedido dispara múltiples jobs de impresión en paralelo a través de una cola con reintentos. Cada impresora tiene su formato y contenido específico.

**Complejidad:** Manejo de impresoras térmicas ESC/POS con diferentes anchos (58mm, 80mm), formatos y cortes de papel.

### 3. Ruteo Automático por Área de Producción

**Problema:** En un pedido puede haber un café (barra) y una hamburguesa (cocina). Cada producto debe ir al KDS correcto.

**Decisión:** Cada categoría de producto tiene asignada un área de producción. El router descompone el pedido y envía cada item al KDS correspondiente. El temporizador de producción empieza independientemente por área.

### 4. División de Cuenta por Comensales

**Problema:** 4 personas en una mesa quieren pagar por separado lo que cada uno consumió.

**Decisión:** El pedido se puede dividir en N subcuentas durante o después del consumo. Cada subcuenta genera su propio ticket y puede pagarse con método diferente (efectivo, tarjeta, mixto).

---

## Diseño UX/UI

### Principios de Diseño para Alta Rotación
```
→ Interfaz táctil optimizada — botones grandes, zonas de toque amplias
→ Colores funcionales por estado (R/A/V) — lectura instantánea
→ Operación con una mano durante el rush
→ Sin interrupciones modales — todo fluye
→ Dark theme para uso prolongado en ambiente de baja luz
```

### Flujo Principal (< 5 taps por venta)
```
Mesa/Turno → Categoría → Productos → Confirmar → Cobrar
```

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

1. **La resiliencia es el feature #1 de un POS:** Un restaurante en hora pico no puede esperar "reiniciar el sistema". Cada segundo de downtime es dinero perdido y clientes frustrados.

2. **Las impresoras térmicas son un mundo aparte:** ESC/POS es un protocolo de los 80s. Cada marca tiene sus quirks. La abstracción con un driver unificado fue una de las mejores decisiones del proyecto.

3. **WebSockets + Redis = tiempo real escalable:** Socket.io con Redis adapter permite escalar a múltiples terminales sin perder sincronización.

4. **El sonido importa:** El KDS de cocina necesita un sonido diferente al de barra. Los cocineros identifican "su" sonido en un ambiente ruidoso.

---

## Autor

**Carlos Clemente Olivares**
Senior Software Engineer | IT/OT Integration Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Clemente-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/carlosclemente-qbs/)
