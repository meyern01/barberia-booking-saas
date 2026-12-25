<img src="img/portada.webp" width="100%" alt="Barbería Fonseca">

# Barbería Fonseca

Una barbería que se agenda sola: el cliente aparta su silla sin llamar ni crear cuenta, y cada barbero lleva su agenda desde su propio panel.

<a href="https://barberia.getkodiak.dev"><img src="img/b-probar.png" height="46" alt="Probarlo en vivo"></a> &nbsp; <a href="https://getkodiak.dev/proyectos/barberia"><img src="img/b-explicacion.png" height="46" alt="Ver pantalla por pantalla"></a>

<img src="img/en-uso.webp" width="100%" alt="Video corto de Barbería Fonseca en uso">

## El problema

Las citas llegaban por WhatsApp y por teléfono a cualquier hora. Había que contestar entre corte y corte, acomodar los horarios a mano y, aun así, a veces dos clientes llegaban a la misma hora.

## Lo que hicimos

Una página con la cara de la barbería, sus barberos y sus precios, conectada a un sistema de reservas. La base de datos impide que un horario se aparte dos veces.

## Pantalla por pantalla

### Para el cliente

<table>
<tr>
<td valign="top" width="50%"><img src="img/reservar.webp" alt="Aparta su silla"><br><b>Aparta su silla</b><br>Escoge servicio, barbero, día y hora. Sólo ve los horarios libres.</td>
<td valign="top" width="50%"><img src="img/trabajos.webp" alt="Ve los cortes"><br><b>Ve los cortes</b><br>Conoce el trabajo de cada barbero antes de decidir.</td>
</tr>
</table>

### Para el barbero y el dueño

<table>
<tr>
<td valign="top" width="50%"><img src="img/citas.webp" alt="Su agenda del día"><br><b>Su agenda del día</b><br>Las reservas llegan solas. Marca la que atendió o bloquea una hora.</td>
<td valign="top" width="50%"><img src="img/horario.webp" alt="Su horario"><br><b>Su horario</b><br>Fuera de sus horas nadie puede reservar.</td>
</tr>
<tr>
<td valign="top" width="50%"><img src="img/ganancias.webp" alt="Lo que lleva ganado"><br><b>Lo que lleva ganado</b><br>Su comisión por día y por servicio.</td>
<td valign="top" width="50%"><img src="img/negocio.webp" alt="El negocio completo"><br><b>El negocio completo</b><br>Lo facturado, las comisiones y cómo va cada barbero.</td>
</tr>
</table>

Los nombres y las cantidades de las imágenes son de ejemplo.

## Flujo del bot de WhatsApp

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

## Tecnología

| Capa | Tecnología |
|---|---|
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| Backend / Datos | Supabase (PostgreSQL, Realtime, Row Level Security) |
| Integraciones | WhatsApp Cloud API (Meta) |
| Tareas programadas | Vercel Cron |
| Despliegue | Vercel |

## Código

El código es privado por acuerdo con el cliente. Puedo enseñarlo funcionando en una llamada.

<details>
<summary><b>In English</b></summary>

<br>

Online booking for a barbershop, with one panel per barber and a business dashboard for the owner. [Try it live](https://barberia.getkodiak.dev). The source code is private under client agreement.

</details>

---

Hecho por [Alfonso Méndez](https://github.com/meyern01) en [Kodiak](https://getkodiak.dev). ¿Quieres algo así para tu negocio? Escribe a [contacto@getkodiak.dev](mailto:contacto@getkodiak.dev).
