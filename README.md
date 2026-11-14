# 🎸 Revival of the Beast
![Texto alternativo de la imagen](rotb.png)
<p align="center">
  <b>Proyecto open-source de preservación e ingeniería inversa para mantener vivo <i>Iron Maiden: Legacy of the Beast</i>.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Fase%20Experimental%20%2F%20Alpha-orange?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/Tech-Python%20%2F%20Flask%20%2F%20Frida-blue?style=flat-square" alt="Tech Stack">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="License">
</p>

---

## ⚡ Visión General del Proyecto

**Revival of the Beast** nace como una iniciativa para contrarrestar la obsolescencia programada y el cierre de servidores de juegos como servicio (GaaS). El objetivo principal es desacoplar el cliente original de Unity (*Iron Maiden: Legacy of the Beast*) de su infraestructura cerrada original, redirigiendo su tráfico hacia un servidor backend de control local (*Flask*) mediante instrumentación dinámica en tiempo de ejecución (*Frida*).

---

## 🗺️ Estado del Proyecto (Roadmap)

> Indicador de Progreso y Roadmap del Servidor Privado (`direct_server.py`)

## 📊 Progreso General
`[████░░░░░░] 37%` — Núcleo de red y parches operativos; persistencia, seguridad e inventarios avanzados en desarrollo.

---

## 1. Autenticación, Seguridad y Conectividad
*Estado General: **65% — Funcional con parches de red, requiriendo hardening de seguridad***

- [x] **Parcheo de APK (Red y SSL):** URLs alternativas configuradas; bypass de errores SSL y conexiones débiles (`weakconnection`) implementado.
- [x] **Endpoint `blackcombPostStart` & Handshake:** Sincronización inicial operativa para cuentas con datos en caché.
- [ ] **Panel de Administración Local (Noticias del Juego):** Ruta integrada en la UI de noticias para modificar en caliente inventarios, personajes, monedas y configurar equipos enemigos de PvP por niveles. *(80% - En curso)*
- [ ] **Instalación sin Root (Shizuku):** En fase de investigación para superar las restricciones de *Scoped Storage* en Android 10+. *(50%)*
- [ ] **Seguridad y Autenticación de Tokens:** Hashes y tokens actuales operan únicamente como textos planos de prueba; pendiente implementar hashing seguro y sesiones cifradas. *(10%)*
- [ ] **Creación de Cuentas y Auth por Credenciales:** Pendiente modelar el registro desde cero y validación por usuario/contraseña. *(0%)*

## 2. Middleware y Mapeo de Red
*Estado General: **80% — Captura de tráfico activa***

- [x] **Middleware de Endpoints y Mapeo:** El sistema intercepta peticiones, responde con estructuras comunes esperadas por el cliente y permite mapear rutas mediante bloqueos controlados.

## 3. Capa de Persistencia y Base de Datos
*Estado General: **30% — Transición en curso***

- [ ] **Migración a SQLite Local:** Transición desde diccionarios estáticos en JSON hacia una base de datos relacional para la persistencia robusta de jugadores y estados. *(30%)*
- [ ] **Gestión de Sesiones Concurrentes:** Control de múltiples estados de usuario en la base de datos del servidor Flask. *(0%)*

## 4. Inventarios, Persistencia y Activos (Assets)
*Estado General: **35% — Parcialmente operativo con dependencias de caché***

- [x] **Base de Datos de Entidades:** Registro completo y documentado de IDs de todos los personajes, Eddies e ítems del juego.
- [ ] **Inventario de Talismanes y Persistencia:** Equipamiento funcional, pendiente de asegurar su persistencia definitiva mediante la base de datos. *(40%)*
- [ ] **Evolución y Despertar (`Awakening`):** Lógica de evolución activa, faltando consolidar su guardado permanente en inventario. *(40%)*
- [ ] **Descarga y Proxy de Assets:** Pendiente implementar el servidor de archivos estáticos para enviar y resolver la descarga de assets requeridos por el cliente. *(0%)*

## 5. Modos de Juego (PvE, PvP, Batalla y Clanes)
*Estado General: **50% — Núcleo funcional con áreas pendientes de registro***

- [x] **Campaña PvE:** Operativa en sus diferentes mundos y dificultades.
- [x] **Gauntlet:** Batallas encadenadas y gestión de `CachePeriodRewards` completamente funcionales.
- [ ] **Arena PvP (Configuración de Equipos):** Creación de equipos enemigos, asignación de ítems en defensa y definición de niveles mediante el panel de administración. *(80%)*
- [ ] **Clanes / Guilds:** Endpoints documentados, sin activación lógica en el servidor. *(20%)*
- [ ] **Arena PvP (Marcadores y Ranks):** Sin registro activo de victorias, empates, derrotas ni actualización de tablas de posiciones. *(0%)*
- [ ] **Modo Batalla (Mecánica de Revivir):** Pendiente activar la opción de revivir al caer en combate. *(0%)*

## 6. Gacha, Misiones, Recompensas y Eventos
*Estado General: **15% — En desarrollo temprano / Faltan análisis***

- [ ] **Libro de Almas (Invocación):** Gacha operativo basado en documentación, con pendiente de refinar tipos de alma específicos (actualmente entrega personajes aleatorios de 4-5★). *(60%)*
- [ ] **Misiones Diarias y Logros:** Análisis inicial realizado, con pruebas de código pendientes de estabilización. *(20%)*
- [ ] **Sistema de Recompensas y Drops:** Sin lógica correcta para la entrega dinámica de llaves, fragmentos, talismanes específicos y calaveras. *(10%)*
- [ ] **Eventos Mensuales:** Completamente inexplorados; aún no se cuenta con documentación ni endpoints identificados relacionados con la rotación de eventos temporales. *(0%)*

## 7. Economía, Tienda, IAP y Sistemas Sociales
*Estado General: **15% — En fases iniciales de solución***

- [ ] **Corrección de Errores Críticos de IAP:** Errores críticos de pagos in-app resueltos a nivel de cliente/servidor para evitar cuelgues. *(50%)*
- [ ] **Tienda del Juego e Intercambios:** Sin avances concretos en la agregación dinámica de ítems, sistemas de intercambio o comercio, y desacoplamiento de la pasarela de Google Play. *(10%)*
- [ ] **Sistema de Troopers:** Endpoint no localizado; componente completamente inexplorado y sin codificar. *(0%)*---

## ⚠️ Aviso Legal
Este repositorio tiene fines estrictamente educativos, de investigación y de preservación de software. No está afiliado ni respaldado por Iron Maiden, Roadhouse Interactive ni Nodding Frog.
