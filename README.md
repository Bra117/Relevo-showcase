<p align="center">
  <img src="icon.png" width="96" alt="Relevo Gym" />
  &nbsp;&nbsp;&nbsp;
  <img src="nutricion-icon.png" width="96" alt="Relevo Nutrición" />
</p>

<h1 align="center">Relevo Gym &amp; Relevo Nutrición</h1>

<p align="center"><b>Cada semana un poco más. Juntos.</b></p>

<p align="center">
  Ecosistema fitness offline-first: <b>Relevo Gym</b> (entrenamiento de fuerza en grupo y comunidad con ranking verificable en vídeo) + <b>Relevo Nutrición</b> (diario de comidas, hidratación y macros sincronizados con tu entreno y sueño).
</p>

<p align="center">
  <a href="https://relevo.webtrader.trade">🔗 Sitio del proyecto (Vercel)</a> ·
  <a href="https://webtrader.trade/relevo/">🏋️ Web Relevo Gym</a> ·
  <a href="https://webtrader.trade/relevo/nutricion/">🥗 Web Relevo Nutrición</a>
</p>

> 🔒 **El código fuente de este proyecto es privado.** Este repositorio es una vista general (arquitectura, funciones, capturas) para portafolio. El código está disponible bajo solicitud en una entrevista.

En producción: **Relevo Gym `0.58.6`** y **Relevo Nutrición `1.2.0`** (proyecto empezado en octubre de 2026). APKs directos desde la web; Google Play en prueba cerrada.

---

## Capturas reales

<p align="center">
  <img src="screenshots/01-hoy.png" width="240" />
  <img src="screenshots/02-entreno-tanteo.png" width="240" />
  <img src="screenshots/03-resumen-puntos.png" width="240" /><br/>
  <img src="screenshots/05-grupo-en-vivo.png" width="240" />
  <img src="screenshots/06-mi-equipo.png" width="240" />
  <img src="screenshots/07-liga.png" width="240" /><br/>
  <img src="screenshots/17-comunidad-salas.png" width="240" />
  <img src="screenshots/18-comunidad-ranking.png" width="240" />
  <img src="screenshots/15-campana-kronno.png" width="240" /><br/>
  <img src="screenshots/16-en-casa.png" width="240" />
  <img src="screenshots/04-progreso.png" width="240" />
  <img src="screenshots/13-manual-musculos.png" width="240" /><br/>
  <img src="screenshots/19-nutricion-hoy.png" width="240" />
  <img src="screenshots/20-nutricion-alimentos.png" width="240" />
  <img src="screenshots/21-nutricion-kronno.png" width="240" />
</p>

<sub>Las capturas salen de la app real, generadas automáticamente en pruebas de Flutter (golden tests).</sub>

## Qué hace

**Relevo Gym (`0.58.6`)**

- **Entreno en vivo:** una persona crea la sesión y los demás entran con un código, en el mismo gimnasio o en distintos (turnos en máquina, simultáneo o circuito intercalado con Socket.IO).
- **Competencia justa y Mi equipo:** Puntos de Relevo sin premiar los kilos absolutos, antorcha semanal, liga, duelo de mejora, retos entre equipos y tarjetas verticales para compartir.
- **Comunidad y Ranking verificable:** salas por gimnasio, torneo y global con fotos con zoom, ❤️ y rutinas importables en un toque; ranking con buscador por músculo/ejercicio, reproductor interno con compresión 720p, código del día y verificación en dos niveles (**Gym + Global**).
- **Gym, Modo En casa y Rutinas:** alterna entre gimnasio y casa sin perder tu rotación, biseries planificadas, historial de rutinas anteriores e importación CSV de Hevy y Strong.
- **Motor de progresión y Campana de Kronno:** 6 modelos (lineal, doble, ondulante, por bloques, triple y densidad) + bandeja unificada en la **Campana de Kronno** con filtros (**Todas, Alertas, Rutina, Sueño, Ejercicios**) y **60 estudios citados**.
- **Discos por lado, gráficas de fuerza y descanso:** calculadora visual de discos, evolución de peso máx. y 1RM con `fl_chart`, dictado por voz, días de descanso fijo, días ligeros, descarga y pausa justificada.

**Relevo Nutrición (`1.2.0`)**

- **Sincronización automática con Relevo Gym:** lee peso corporal, entreno en gym o casa (`+100` / `+140` / `+220 kcal` en carbohidratos) y alerta si dormiste menos de `6 h`.
- **Calculadora de metas y diario completo:** ecuación **Mifflin-St Jeor**, multiplicadores de porción (`0.5×–3×`), catálogo de `41+` alimentos Latam/USDA, creación de alimentos propios, combos rápidos, hidratación (`2500 ml`) e historial semanal.
- **Transparencia y monetización híbrida:** fuentes alimenticias visibles (**USDA FoodData Central**, **INN / INCAP LATINFOODS**, **ISSN / Morton et al.**), anuncios **Google AdMob** discretos, vídeo recompensado `24 h` para ideas de menú y **Pase único sin anuncios** compartido con Relevo Gym.

## Arquitectura

```
 Apps Flutter (Relevo Gym + Nutrición)       Backend compartido
 ┌──────────────────────────────────┐        ┌──────────────────────────────┐
 │ SQLite + cola de sync (Gym)      │  REST  │ Node.js + TypeScript         │
 │ SharedPreferences offline (Nutri)│◄──────►│ Express (auth JWT, sync,     │
 │ Motor de progresión & Kronno     │ Socket │ ecosistema, comunidad, AdMob)│
 └──────────────────────────────────┘        │ Socket.IO (en vivo)          │
                                             │ PostgreSQL                   │
                                             └──────────────────────────────┘
```

- **Offline-first:** cada cambio en Relevo Gym se guarda en SQLite con cola transaccional incremental; Relevo Nutrición persiste localmente por día, hidratación y platos propios sincronizando con `/api/ecosistema/*` y `/api/nutricion/*`.
- **Seguridad y verificación:** JWT, validación de archivos multimedia por bytes mágicos y moderación en `/panel`.
- **Pruebas automatizadas:** +460 pruebas en Relevo Gym, pruebas de widgets/lógica en Relevo Nutrición y 16 suites (`142` pruebas) de integración en backend contra PostgreSQL.

## Stack

| Capa | Tecnologías |
|---|---|
| Apps | Flutter, Dart, sqflite (SQLite), SharedPreferences, socket_io_client, workmanager, flutter_local_notifications, awesome_notifications, speech_to_text, fl_chart, video_player, google_mobile_ads |
| Backend | Node.js, TypeScript, Express, Socket.IO, JWT |
| Base de datos | PostgreSQL |
| Pruebas y Web | flutter_test (unitarias, widgets, golden), Vitest, Next.js (Vercel) |

---

Desarrollado por **Airan Bracamonte** · [LinkedIn](https://www.linkedin.com/in/airan-bracamonte) · [Portafolio](https://airanbracamonte.vercel.app)
