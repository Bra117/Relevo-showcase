<p align="center">
  <img src="icon.png" width="96" alt="Relevo" />
</p>

<h1 align="center">Relevo</h1>

<p align="center"><b>Cada semana un poco más. Juntos.</b></p>

<p align="center">
  App de entrenamiento de fuerza para grupos de amigos:<br/>
  cada quien con su peso, todos compitiendo contra sí mismos, y un coach que cita estudios.
</p>

<p align="center">
  <a href="https://relevo.webtrader.trade">🔗 Sitio del proyecto</a> ·
  <a href="https://webtrader.trade/relevo/">👥 Página para usuarios</a>
</p>

> 🔒 **El código fuente de este proyecto es privado.** Este repositorio es una vista general (arquitectura, funciones, capturas) para portafolio. El código está disponible bajo solicitud en una entrevista.

En producción, versión 0.49.0 (proyecto empezado en octubre de 2026). APK desde la página; Google Play en prueba cerrada.

---

## Capturas reales

<p align="center">
  <img src="screenshots/01-hoy.png" width="240" />
  <img src="screenshots/02-entreno-tanteo.png" width="240" />
  <img src="screenshots/03-resumen-puntos.png" width="240" /><br/>
  <img src="screenshots/05-grupo-en-vivo.png" width="240" />
  <img src="screenshots/06-mi-equipo.png" width="240" />
  <img src="screenshots/07-liga.png" width="240" /><br/>
  <img src="screenshots/04-progreso.png" width="240" />
  <img src="screenshots/10-musculos-del-dia.png" width="240" />
  <img src="screenshots/11-sueno.png" width="240" /><br/>
  <img src="screenshots/13-manual-musculos.png" width="240" />
  <img src="screenshots/08-hoy-claro.png" width="240" />
</p>

<sub>Las capturas salen de la app real, generadas automáticamente en un test de Flutter (golden tests).</sub>

## Qué hace

**Para entrenar en grupo**

- **Entreno en vivo**, en el mismo gimnasio o en gimnasios distintos: una persona crea la sesión y los demás entran con un código. La app lleva los turnos en la máquina, el ritmo de cada quien o un **circuito intercalado** (el descanso de uno es el trabajo del otro).
- **Competencia justa:** cada quien se compara consigo mismo. Los **Puntos de Relevo** premian entrenar, cumplir series, romper récords y ser constante; el peso no da puntos.
- **La antorcha:** una racha de todo el equipo que se mantiene encendida mientras cada quien entrene en la semana.
- **Mi equipo:** liga semanal (una carrera en una pista), duelo de mejora, récords del mes, entrenos compartidos y rutina del equipo.
- **Reto entre equipos:** una semana contra otro equipo; gana el que más entrena y más entrena junto en vivo, dividido entre los miembros para que uno chico compita igual que uno grande.
- **Compartir en historias:** al terminar, una imagen vertical para Instagram, TikTok o WhatsApp.

**Para cada persona**

- **Motor de progresión** con 6 modelos (lineal, doble, ondulante, por bloques, triple y densidad) que calcula la próxima sesión y explica cada decisión en lenguaje normal.
- **Kronno, el coach:** consejos tras cada serie, al terminar y al armar la rutina, cada uno con el estudio del que sale (53 fuentes). Sin estudio, no hay consejo ni número.
- **Primer día sin adivinar:** la primera serie es de tanteo y con ella se calcula el peso del resto.
- **Día ligero y semana de descarga:** en un día ligero Kronno baja el peso y las series; cuenta como entrenado, pero no para la progresión.
- **Tu año:** calendario del mes con los días seguidos unidos como un testigo, o un anillo de 53 semanas.
- **Rangos y medallas:** tu rango es el disco que levantas (de 5 a 25 kg) y 7 medallas de 5 niveles.
- **Dictado por voz** de las series ("20 kilos 12 repeticiones"), peso corporal, proteína y sueño.
- **Mapa muscular**, volumen semanal por músculo y proyección del 1RM.
- **Funciona sin internet:** todo se guarda en el teléfono y se sincroniza cuando hay conexión.
- Diseño propio con los colores de los discos de competencia, tema oscuro y claro, widget de Android y notificaciones.

## Arquitectura

```
 App Flutter (Android / iOS)                Backend
 ┌──────────────────────────┐               ┌──────────────────────────────┐
 │ Pantallas                │               │ Node.js + TypeScript         │
 │ Motor de progresión      │  REST + JWT   │ Express (cuentas, sync,      │
 │ y coach (Dart puro)      │◄─────────────►│ equipos, versión)            │
 │ SQLite + cola de sync    │  Socket.IO    │ Socket.IO (sesiones en vivo) │
 └──────────────────────────┘               │ PostgreSQL                   │
                                            └──────────────────────────────┘
```

- **Offline-first:** cada cambio se guarda en SQLite y deja una operación en una cola de salida, en la misma transacción. Un cambio solo sale de la cola cuando el servidor lo confirma.
- **Sincronización incremental:** subida de cambios y bajada por versión (`desde=N`). En los conflictos gana el cambio más reciente, y los borrados son lógicos para que también viajen.
- **Sesiones en vivo en tiempo real** con Socket.IO. Si se pierde la conexión, las series quedan en cola y se envían en orden al reconectar.
- **Motor de progresión y coach aislados** en Dart puro, cubiertos con pruebas unitarias. Los puntos se calculan igual en la app y el servidor, con casos de prueba compartidos.
- **Actualizaciones:** el servidor anuncia la versión publicada y la app muestra solo las novedades que no vio.
- **Pruebas:** 42 archivos en la app (unitarias, de widgets y golden) y 14 en el backend, contra un PostgreSQL temporal.

## Stack

| Capa | Tecnologías |
|---|---|
| App | Flutter, Dart, sqflite (SQLite), socket_io_client, workmanager, flutter_local_notifications, awesome_notifications, speech_to_text, fl_chart |
| Backend | Node.js, TypeScript, Express, Socket.IO, JWT |
| Base de datos | PostgreSQL |
| Pruebas | flutter_test (unitarias, de widgets y golden), pruebas de integración del backend |

---

Desarrollado por **Airan Bracamonte** · [LinkedIn](https://www.linkedin.com/in/airan-bracamonte) · [Portafolio](https://airanbracamonte.vercel.app)
