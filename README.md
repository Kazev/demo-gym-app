<img src="docs/logo.png" alt="Logo de Demo Gym" width="110">

# Demo Gym

App web instalable (PWA) para gimnasios: los alumnos siguen su rutina, registran cada serie y ganan experiencia; los profesores administran alumnos, rutinas, asistencia y cuotas desde el celular o la PC.

> Presentación de un proyecto real, en uso en un gimnasio. La marca, las personas y los datos que se ven son inventados. Este repositorio no incluye el código: está en uno privado y puedo mostrarlo a pedido.

![Recorrido por la app: un alumno entrena y el profe lo ve en su panel](docs/demo.gif)

[Ver el video en mejor calidad](docs/demo.mp4)

## Capturas

**Alumno (celular)**

<p>
  <img src="docs/capturas/inicio.png" alt="Inicio del alumno" width="31%">
  <img src="docs/capturas/rutina.png" alt="Rutina" width="31%">
  <img src="docs/capturas/nivel.png" alt="Nivel y recompensas" width="31%">
  <img src="docs/capturas/desafios.png" alt="Desafíos" width="31%">
  <img src="docs/capturas/progreso.png" alt="Progreso" width="31%">
  <img src="docs/capturas/cuota.png" alt="Cuota" width="31%">
</p>

**Profes y recepción (PC)**

<p>
  <img src="docs/capturas/panel-alumnos.png" alt="Lista de alumnos" width="48%">
  <img src="docs/capturas/panel-ficha.png" alt="Ficha de un alumno" width="48%">
  <img src="docs/capturas/panel-cuotas.png" alt="Cuotas" width="48%">
  <img src="docs/capturas/panel-estadisticas.png" alt="Estadísticas" width="48%">
  <img src="docs/capturas/panel-caja.png" alt="Caja" width="48%">
  <img src="docs/capturas/recepcion.png" alt="Pantalla de recepción con QR y DNI" width="48%">
  <img src="docs/capturas/recepcion-navidad.png" alt="Recepción en modo navideño" width="48%">
</p>

## Qué hace

**Alumnos**
- Rutina del día y registro de cada serie (peso, repeticiones, "última vez") con temporizador de descanso.
- Quien tiene permiso del profe arma su propia rutina y la ajusta mientras entrena: cambiar o quitar ejercicios, sumar o quitar series.
- Experiencia, niveles, recompensas, desafíos y ranking por grupos. La XP premia la constancia, no el peso levantado.
- Progreso: evolución por ejercicio, marcas personales y hábitos.
- Asistencia con un QR que rota cada 30 segundos en la pantalla de recepción, o con el DNI sin celular.
- Pago de la cuota con comprobante y recordatorios push.

**Profesores y administradores**
- Alumnos, formularios de ingreso, notas privadas y alertas (sin rutina, sin entrenar, revisión pendiente).
- Biblioteca de ejercicios y plantillas de rutina que se copian al asignarlas.
- Cuotas, asistencia, mensajes, avisos, estadísticas y registro automático de errores.
- Alta de socios con o sin app (DNI obligatorio), cuentas dadas de baja que se reactivan al cobrar y días de gracia configurables.
- Caja diaria y mensual, venta de productos y stock, turnos con cupo, profesores (horas y liquidación) e informes exportables.
- Cumpleaños de la semana en el panel, con saludo por WhatsApp.

**Recepción**
- Pantalla con QR y teclado para DNI, sonidos generados en el navegador (sin archivos de audio).
- Festejo cuando entra alguien que cumple años, y modo navideño automático del 8/12 al 6/1 (nieve, guirnaldas, trineo) con un modo liviano que se activa solo en PCs lentas.

## Tecnologías

| Parte | Tecnología |
|---|---|
| Interfaz | React 18, TypeScript, Vite, CSS propio |
| PWA | Service worker con Workbox y actualización automática |
| Datos y cuentas | Supabase: PostgreSQL y Auth |
| Notificaciones | Web Push desde una Edge Function (Deno), con `pg_cron` y `pg_net` |
| Pruebas | 80 pruebas de permisos y reglas sobre PGlite, sin internet |

## Decisiones técnicas

- **La seguridad está en la base.** Cada tabla tiene Row Level Security: manipular la app no da acceso a datos ajenos.
- **Las reglas también.** XP, un entrenamiento por día, suspensión por cuota vencida y alta de cuentas se resuelven con funciones y triggers de PostgreSQL.
- **Altas controladas.** Registrarse requiere una palabra clave diaria, y la cuenta se activa escaneando el QR del gimnasio.
- **Base versionada.** 53 migraciones numeradas; las pruebas las ejecutan desde cero en cada corrida.
- **Sin servidor propio.** Sitio estático más Supabase.

## Derechos

Todos los derechos reservados. Las imágenes y el video se publican como muestra de portfolio.
