<div align="center">

# 💈 Barbería SaaS — Sistema de gestión y reservas

**Reservas en tiempo real con bot de WhatsApp, recordatorios automáticos y dashboard financiero por barbero.**
<br/>
*Real-time booking system with a WhatsApp bot, automated reminders and a per-barber financial dashboard.*

[![Demo](https://img.shields.io/badge/Ver_demo-Live_demo-2EC4B6?style=for-the-badge)](https://barberia-fonseca.vercel.app)
![Estado](https://img.shields.io/badge/Estado-En_producci%C3%B3n-22c55e?style=for-the-badge)
![Hecho por Kodiak](https://img.shields.io/badge/Hecho_por-Kodiak-0B1F33?style=for-the-badge)

<img src="https://skillicons.dev/icons?i=nextjs,ts,supabase,postgres,tailwind,vercel&theme=dark" alt="Stack" />

</div>

<!-- 📸 Agrega aquí una captura de la agenda (guárdala en /docs):
<p align="center"><img src="docs/agenda.png" width="90%" alt="Agenda de la barbería" /></p>
-->

---

## 📌 El problema · The problem

Agendar citas a mano por mensaje es lento y propenso a errores: citas duplicadas, clientes que no llegan y poca visibilidad de lo que genera cada barbero.

> *Booking by hand over chat is slow and error-prone: double bookings, no-shows and little visibility on each barber's revenue.*

## ✨ Funcionalidades · Features

- 📅 **Reservas en tiempo real** con paneles para barberos y para el administrador.
- 🚫 **Prevención de doble reservación a nivel de base de datos**, no solo en la interfaz.
- 🤖 **Bot conversacional de WhatsApp** (API oficial de Meta) con máquina de estados persistida y **sugerencia automática de horarios**.
- ⏰ **Recordatorios automáticos** y **detección de clientes que no llegaron** (no-shows) con tareas programadas.
- 💰 **Dashboard financiero** con comisiones por barbero.

## 🤖 Flujo del bot de WhatsApp · Bot flow

```mermaid
stateDiagram-v2
    [*] --> Saludo
    Saludo --> ElegirServicio
    ElegirServicio --> ElegirBarbero
    ElegirBarbero --> SugerirHorario
    SugerirHorario --> Confirmar
    Confirmar --> Agendado: acepta
    Confirmar --> SugerirHorario: otro horario
    Agendado --> Recordatorio: Vercel Cron
    Recordatorio --> [*]
```

## 🧰 Stack

| Capa | Tecnología |
|---|---|
| Frontend | Next.js 14 · TypeScript · Tailwind CSS |
| Backend / Datos | Supabase (PostgreSQL, Realtime, Row Level Security) |
| Integraciones | WhatsApp Cloud API (Meta) |
| Tareas programadas | Vercel Cron |
| Despliegue | Vercel |

## 📸 Capturas · Screenshots

<!-- Agrega capturas en /docs y descomenta:
| Agenda | Bot de WhatsApp | Finanzas |
|---|---|---|
| ![](docs/agenda.png) | ![](docs/bot.png) | ![](docs/finanzas.png) |
-->

## 🔒 Código · Source code

El código es **privado por acuerdo con el cliente**. El demo en vivo está disponible arriba.
<br/>*Source code is private under client agreement — see the live demo above.*

---

<div align="center">

Desarrollado por **[Alfonso Méndez](https://github.com/meyern01)** · **[Kodiak](https://getkodiak.dev)**

</div>
