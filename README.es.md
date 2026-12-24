# Polymarket Autopilot Strategies Bot: bot multiusuario controlado por Telegram para rondas BTC Up or Down

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Interface](https://img.shields.io/badge/interface-Telegram-blue)
![Language](https://img.shields.io/badge/engine-Go-00ADD8)
![Default mode](https://img.shields.io/badge/default%20mode-paper-success)
![For sale](https://img.shields.io/badge/for%20sale-not%20yet-lightgrey)

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Türkçe](README.tr.md) · **Español**

> **Esta es una página de demostración.** El motor, el código de las estrategias y la descripción completa están en un repositorio privado. **Para acceder a los originales, escriba a [epiai.lab@gmail.com](mailto:epiai.lab@gmail.com).** Estamos dispuestos a colaborar.

**Polymarket Autopilot Strategies Bot** es un bot de Telegram con un motor de trading para las rondas de Bitcoin «Up or Down» de Polymarket (5 minutos y 15 minutos). Un servidor atiende a muchos usuarios. El administrador decide quién obtiene acceso y por cuánto tiempo. Cada usuario carga sus propias claves, elige estrategias listas y define sus propias reglas de riesgo.

> **Aviso legal.** Este proyecto está en desarrollo y no es asesoramiento financiero. En esta etapa no se vende nada. Los resultados de pruebas pasadas no prometen resultados futuros. Operar en mercados de predicción y con criptomonedas es arriesgado y está restringido en algunos países: compruebe usted mismo la legislación local y las condiciones de Polymarket. **El modo Paper es el predeterminado. El modo Live es decisión y riesgo propios del usuario.** Algunas estrategias no están validadas y funcionan solo en modo Paper. Este proyecto no está afiliado a Polymarket.

## Interfaz

Las capturas de pantalla son ejemplos de la interfaz tomados en una cuenta nueva sin operaciones. Los números son cero a propósito.

| Menú principal | Ajustes del bot | Perfil del usuario | Estadísticas de la billetera |
|---|---|---|---|
| ![Menú principal](assets/bot-main-menu.png) | ![Ajustes del bot](assets/bot-settings.png) | ![Perfil del usuario](assets/bot-profile.png) | ![Estadísticas de la billetera](assets/bot-wallet-stats.png) |

El mensaje bajo el menú principal es la protección tras un reinicio: los bots están detenidos y el trading se reanuda solo cuando el usuario pulsa Start en Bot Settings.

**Watchdog.** El estado de cada módulo del motor; en el momento de la captura de pantalla, todos están en buen estado.

![Módulos de Watchdog](assets/bot-watchdog.png)

## Cómo funciona

| Parte | Qué hace |
|---|---|
| Acceso | Un usuario nuevo puede abrir el bot, pero no ve nada hasta que el administrador lo apruebe. El administrador fija el periodo de acceso. |
| Administrador | Gestiona el acceso, ve el estado del servicio (Watchdog) y recibe mensajes de emergencia. Las condiciones de acceso y el pago se gestionan a través de la cuenta de Telegram del administrador. |
| Claves | Cada usuario carga sus propias claves de Polymarket. Las posiciones y los ajustes se guardan por usuario. |
| Estrategias | Un usuario puede ejecutar varias estrategias al mismo tiempo. El número de ranuras depende del rol. |
| Riesgo | Tamaño de la posición, stop loss, take profit, parada por drawdown, horario de trading, alertas. |
| Órdenes | El bot abre posiciones con **órdenes limitadas** y con **órdenes de mercado**. |
| Pruebas | Un usuario puede probar una estrategia y el bot en Telegram, en modo Paper, antes de operar en real. Para iniciar una prueba, el propietario del proyecto inicia el motor. |
| Modos | **Paper**: operaciones virtuales a precios en tiempo real, el predeterminado. **Live**: la cuenta real del usuario. |
| Idiomas | Ruso e inglés. La interfaz y las alertas del sistema siguen el idioma que elige el usuario. |
| Datos | El bot guarda el ID numérico de Telegram, el rol, el periodo de acceso, el idioma y los ajustes. No se recopilan nombres ni números de teléfono. |

## Fiabilidad

- **Reinicio automático.** El motor reinicia por sí mismo un servicio que falla. Tras 10 intentos fallidos, el trading se pausa.
- **Mensajes de emergencia.** El administrador recibe un mensaje de Telegram cuando un flujo de datos falla o se recupera.
- **Watchdog.** Una pantalla de estado muestra el estado de cada servicio, la carga del servidor y el tiempo de respuesta de las interfaces de Polymarket y del exchange.
- El **modo multiusuario** fue probado por el propietario del proyecto.

## Paquete completo (repositorio privado)

El repositorio privado incluye más de lo que muestra esta página de demostración:

- el motor y el bot de Telegram (Go);
- el panel: un gráfico de precios y señales, con datos recopilados en el servidor;
- el backtester: scripts de Python, configuraciones y una herramienta de reproducción en Go;
- los módulos de estrategias y los scripts de despliegue.

Las claves de API no están incluidas. Para acceder, escriba a epiai.lab@gmail.com.

## Tecnología

| Parte | Qué se usa |
|---|---|
| Motor y bot de Telegram | Go |
| Interfaz de control | Bot de Telegram (el administrador y los usuarios lo gestionan todo desde Telegram) |
| Usuarios, ajustes y operaciones | Base de datos SQLite |
| Mensajes entre el motor y el bot | Redis |
| Backtests y herramientas de investigación | Python (privado) |
| Scripts de despliegue | Shell |

## Servidor

| | |
|---|---|
| Mínimo | 4 núcleos de CPU y 4 GB de RAM. Es suficiente para unos 4 clientes. |
| Más usuarios | Se necesita un servidor más grande. |
| Ubicación | Se recomiendan servidores en las regiones EU1 y EU2: se espera que tengan el menor retardo hacia las interfaces Polymarket CLOB, Gamma y Data. |

## Resultados de las estrategias (backtests)

**Cuenta real.** Captura de pantalla de la cuenta real de Polymarket donde se probaron en vivo distintas estrategias con dinero real. El gráfico de ganancias y pérdidas de todo el periodo muestra crecimiento. Los importes están ocultos. A continuación: resultados de backtests individuales con datos históricos.

![Cuenta real de Polymarket: gráfico de ganancias y pérdidas, importes ocultos](assets/real-account.png)

Estas estrategias se comprobaron con datos históricos. El código de las estrategias no está publicado y los nombres son códigos cortos.
**El win rate es la proporción de señales correctas. No es beneficio.** Los resultados pasados no garantizan resultados futuros.

| Estrategia | Win rate | Señales | Por día | Cómo se probó |
|---|---|---|---|---|
| AF 5m | 81.3% (base 59.8%) | 75 | ~12 | out-of-sample, 7.4 días |
| AF 15m | 50.0% (base 17.0%) | 26 | ~4 | out-of-sample, 7.4 días |
| AF v5s 5m | 76.4% | 161 | ~27 | out-of-sample, 7.4 días |
| AF v5s 15m | 43.6% | 55 | ~9 | out-of-sample, 7.4 días |
| CONS3 T1 | 76% | 134 | 5.6 | mismo periodo que el ajuste, 23.8 días |
| CONS3 T2 | 69% | 272 | 11.4 | mismo periodo que el ajuste, 23.8 días |
| CONS3 T3 | 62% | 403 | 16.9 | mismo periodo que el ajuste, 23.8 días |
| CONS3 T4 | 66% | 529 | 22.2 | mismo periodo que el ajuste, 23.8 días |
| CONS3 T5 | 62% | 864 | 36.3 | mismo periodo que el ajuste, 23.8 días |
| CONS3+ (3 de 4 confirmaciones) | 72% | 162 | 6.8 | mismo periodo que el ajuste |
| F1 | 74% | 137 | 5.8 | mismo periodo que el ajuste |
| F2 | 73% | 162 | 6.9 | mismo periodo que el ajuste |
| F3 | 73% | 162 | 6.9 | mismo periodo que el ajuste |
| D0 (base, Bybit/Binance) | 53.5% / 52.6% (hold-out 56.1% / 55.7%) | 3382 / 3526 | 198.9 / 207.4 | 17 días + 7 días hold-out; resultado negativo |
| D0C | 63.1% | 225 | no indicado | 15 días; celdas elegidas de una cuadrícula |
| D0_MACCI | 58.9% | 399 | no indicado | 15 días; celdas elegidas de una cuadrícula |
| IS20 (Go replay) | 59.57% | 47 | no indicado | reproducción de ticks, 8 días |
| IS20 (Python screen) | 50.00% | 158 | no indicado | instantáneas, 22 días; el resultado cambia de signo entre ejecuciones |
| IS20 (TWAP screen) | 61.6% | 242 | no indicado | 38 días con huecos |
| Atlas C1 / C2 / C3 / C5 (hold-out) | 54.9% / 48.3% / 67.4% / 82.9% | 51 / 60 / 46 / 146 | no indicado | hold-out; los informes las llaman muertas |
| Market making, static grid, trend grid, two-stage entry | no aplicable | no aplicable | no aplicable | probado; resultado monetario negativo |
| SuperTrend | no incluido | | | probado, mal resultado, excluido de la publicación |

Una parte de las pruebas usó un conjunto público de datos de cotizaciones de 7 días de un repositorio de terceros. Algunas estrategias omiten las horas de apertura del mercado de EE. UU. en días laborables, cuando los precios se mueven rápido.

## Planes

- Roles que dependen de un plan tarifario.
- Colaboración abierta con especialistas, por invitación.

Los detalles sobre seguridad y limitaciones están en la descripción privada, disponible por invitación.

> **Sobre la traducción.** Esta página fue traducida por un modelo de IA y puede contener errores. Si encuentra un error, escriba a epiai.lab@gmail.com o [abra una incidencia en GitHub](https://github.com/Episode-lab/Polymarket-Autopilot-Strategies-Bot/issues) e indique dónde está.
