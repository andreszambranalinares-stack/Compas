<div align="center">

<img src="recursos/logo.svg" alt="Logo de Compás" width="96">

# Compás

Panel de macros para Windows controlado desde una tablet Android.

[![Versión](https://img.shields.io/badge/versión-0.8.7-1D4ED8)](CHANGELOG.md)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-262626)](LICENSE)
[![Windows 10 y 11](https://img.shields.io/badge/PC-Windows%2010%20%7C%2011-0078D4)](#instalación)
[![Node 22.13+](https://img.shields.io/badge/Node-22.13%2B-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org)

<img src="docs/capturas/demo.gif" alt="Demostración: se tocan teclas, se abre una carpeta, se desliza entre páginas y se cambia de lista" width="800">

</div>

## Índice

- [Descripción](#descripción)
- [Capturas](#capturas)
- [Funcionalidades](#funcionalidades)
- [Arquitectura](#arquitectura)
- [Seguridad](#seguridad)
- [Instalación](#instalación)
- [Desarrollo](#desarrollo)
- [Versiones y hoja de ruta](#versiones-y-hoja-de-ruta)
- [Licencia y créditos](#licencia-y-créditos)

## Descripción

Compás es una alternativa de código abierto a un Stream Deck. Cada tecla de la tablet ejecuta en el PC lo que se haya configurado: un atajo, abrir un programa, silenciar el micrófono en Discord o cambiar de canción. La comunicación va por la red local, sin cuentas, sin nube y sin telemetría.

Funciona con cualquier tablet Android y un navegador (Brave o Chrome). Se desarrolla y prueba con una TCL Tab 11. Las teclas miden al menos 96 px, el carrusel sigue al dedo y la tablet vibra al tocar.

## Capturas

<table>
  <tr>
    <td width="50%"><img src="docs/capturas/panel.png" alt="Panel con la lista Streaming"><br><sub>Panel. Cada lista tiene sus páginas de teclas.</sub></td>
    <td width="50%"><img src="docs/capturas/edicion.png" alt="Modo edición con marco azul y menú en cada tecla"><br><sub>Modo edición: arrastrar, copiar, deshacer y rehacer.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/capturas/editor-tecla.png" alt="Editor de una tecla interruptor con dos estados"><br><sub>Editor de tecla. Interruptor de dos estados para silenciarse en Discord.</sub></td>
    <td><img src="docs/capturas/editor-logos.png" alt="Selector de logos de marcas con buscador"><br><sub>Iconos y logos, con buscador en español.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/capturas/lista-trabajo.png" alt="Lista Trabajo con atajos y accesos a programas"><br><sub>Varias listas: una para streaming, otra para trabajar.</sub></td>
    <td><img src="docs/capturas/carpeta.png" alt="Carpeta Escenas abierta con la tecla Volver"><br><sub>Carpetas de hasta 3 niveles, con tecla Volver fija.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/capturas/editor-apps.png" alt="Paso Abrir app con una rejilla de apps del menú Inicio"><br><sub>Abrir app: cualquier aplicación del menú Inicio, también de la Store, con su icono.</sub></td>
    <td><img src="docs/capturas/editor-windows.png" alt="Paso Windows con la acción Apagar y confirmación"><br><sub>Acciones de Windows con confirmación y cuenta atrás.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/capturas/ventana-pc.png" alt="Ventana de Compás en el PC con el código de emparejamiento"><br><sub>Ventana del PC: emparejar, revocar tablets y copias de seguridad.</sub></td>
    <td><img src="docs/capturas/ajustes.png" alt="Ajustes del panel"><br><sub>Ajustes: pantalla completa, vibración y PIN de edición.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/capturas/galeria.png" alt="Diálogo Página desde plantilla"><br><sub>Galería de plantillas: una página de teclas lista en 4 toques.</sub></td>
    <td><img src="docs/capturas/editor-atajo-app.png" alt="Paso Atajo en una app con opera.exe elegido"><br><sub>Atajo en una app, aunque esté detrás de otras ventanas.</sub></td>
  </tr>
</table>

Las capturas salen de un perfil de ejemplo y se regeneran con `npm run capturas`.

## Funcionalidades

### Tablet

- Listas, páginas y carpetas. Rejilla de 3 x 2 a 8 x 4, deslizamiento entre páginas y carpetas de hasta 3 niveles.
- Cuatro tipos de tecla: macro, interruptor de dos estados, carpeta e ir a otra lista.
- Dieciséis tipos de paso: atajo, atajo en una app, mantener o soltar tecla, escribir texto, ratón, multimedia, volumen y micrófono, abrir app, abrir web, esperar, enfocar o cerrar ventana, repetir, acciones de Windows, abrir programa y ejecutar script.
- Abrir cualquier app del menú Inicio, incluidas las de la Microsoft Store, desde una rejilla con iconos y buscador.
- Cada web se abre en el navegador predeterminado u otro instalado (Brave, Chrome, Opera GX), en ventana nueva o en privado.
- Acciones de Windows: bloquear, apagar la pantalla, suspender, reiniciar y apagar. Las delicadas piden confirmación, y reiniciar y apagar esperan 10 s con un botón para parar.
- Si la ventana activa está abierta como administrador y Windows descarta las teclas, la tecla lo indica en lugar de devolver "ok".
- Pulsación larga con su propia macro y confirmación (mantener 1 s o preguntar) para teclas delicadas.
- Cola de hasta 5 macros y botón Parar, que suelta las teclas que hayan quedado pulsadas.
- Más de 2.300 iconos de Lucide, más de 3.400 logos de marcas e imágenes propias con recorte. Los GIF se animan si se activa (hasta 6 por página).
- Edición: arrastrar teclas entre páginas y listas, copiar y pegar, deshacer y rehacer (50 cambios) y pintar todas las teclas de un color.
- Datos en vivo en las teclas: hora, uso de CPU y memoria, temperatura y uso de la gráfica NVIDIA, y lo que suena en el PC con su portada.
- Plantillas para apps, multimedia, Windows, navegador, productividad y Discord, una a una o por página.
- Discord: plantillas para silenciarse y ensordecerse con F13 y F14, que funcionan con Discord en segundo plano.

### PC

- Icono en la bandeja y arranque con Windows. Si Compás se cierra por un error, se vuelve a abrir.
- Editor en el PC, con permiso para abrir programas y ejecutar scripts.
- Importar y exportar listas en `.zip`. Lo importado no se ejecuta hasta aprobarlo en el PC.
- Copias de seguridad diarias (se conservan 7) y restauración con un clic.
- Instalador sin permisos de administrador, con Node y AutoHotkey incluidos. Si una actualización no arranca, vuelve a la versión anterior.

## Arquitectura

```mermaid
flowchart LR
    T["Tablet<br/>Brave, panel web"] -- "HTTPS y WebSocket<br/>WiFi de casa" --> S["Servidor Compás<br/>Node, Fastify"]
    P["Ventana del PC<br/>solo 127.0.0.1"] --> S
    S --> D[("SQLite<br/>perfil e imágenes")]
    S -- "órdenes cerradas" --> A["Ayudante<br/>AutoHotkey v2"]
    A --> W["Windows<br/>teclas, ratón, volumen, programas"]
```

- Servidor: Node 22 y TypeScript sin compilar, con Fastify. Sirve el panel por HTTPS en la red local y la ventana del PC solo en `127.0.0.1`.
- Panel: HTML, CSS y JavaScript sin frameworks ni compilación. Recibe los cambios por WebSocket y se instala como app en la pantalla de inicio.
- Motor de macros: el servidor ejecuta los pasos uno a uno y envía a un ayudante de AutoHotkey v2 órdenes de una lista cerrada, con los argumentos en hexadecimal. Nunca se construye código a partir del texto del usuario.
- Datos: un perfil en SQLite con número de revisión para detectar conflictos si se edita desde dos sitios a la vez. Las imágenes se convierten a WebP de 512 px con sharp.

Las decisiones de diseño están en [docs/decisiones](docs/decisiones/) y la especificación completa en [docs/especificacion.md](docs/especificacion.md).

## Seguridad

- Certificado propio: Compás crea su autoridad local y la tablet confía en ella una sola vez, de modo que la conexión va cifrada sin depender de internet.
- Emparejamiento con un código de 6 cifras que caduca a los 2 minutos y admite 5 intentos. Cada tablet recibe un token en una cookie `HttpOnly`; el PC solo guarda su hash y puede revocarlo al instante.
- Los programas y scripts solo se crean y se cambian desde el PC. La tablet puede usarlos.
- Un ajuste de la ventana del PC deja la tablet solo para usar teclas, útil si se comparte.
- Todo lo que entra por la red se valida con Zod, y cada petición que modifica datos exige las cabeceras `Origin` y `X-Compas`.
- El registro no guarda tokens, códigos ni el texto de las macros.

## Instalación

Descarga `Compas-x.y.z-windows-x64.zip` de la [última versión](https://github.com/andreszambranalinares-stack/Compas/releases/latest), descomprímelo y ejecuta `Instalar Compás.cmd`. No necesita permisos de administrador.

Para conectar la tablet:

1. En el PC, abre Compás desde la bandeja. La ventana muestra la dirección para la tablet y el certificado.
2. En la tablet, instala el certificado desde Ajustes, Seguridad, Más ajustes de seguridad, Instalar desde el almacenamiento, Certificado de CA.
3. Abre en Brave la dirección que muestra el PC, por ejemplo `https://192.168.1.131:8443`.
4. En el PC, pulsa Mostrar código y escríbelo en la tablet.
5. En Brave, abre el menú y elige Añadir a la pantalla de inicio.

La primera vez, Windows pregunta si Node puede usar la red. Permite solo Redes privadas.

## Desarrollo

Requiere Node 22.13 o posterior.

```sh
npm install
npm run preparar   # descarga AutoHotkey v2 portátil, comprobado con su SHA-256
npm run inicio     # arranca Compás con los datos en datos-dev/
```

| Comando | Descripción |
| --- | --- |
| `npm run inicio` | Arranca Compás. Ventana del PC en `http://localhost:8444`. |
| `npm run comprobar` | Tipos, pruebas y revisión de la documentación. |
| `npm run paquete` | Crea el instalable en `dist/` (`-- --publico` para el de Releases). |
| `npm run capturas` | Regenera las capturas y el GIF del README (necesita ffmpeg). |

### Pruebas

Hay 86 pruebas automáticas con `node:test`, incluidas pruebas de navegador con Playwright que recorren el panel en Chromium a tamaño de tablet. Cada criterio de aceptación de la especificación tiene su prueba. Además:

- `npm run prueba:real` pulsa teclas en un Bloc de notas y comprueba el resultado.
- `npm run prueba:larga -- 480` mantiene Compás 8 horas pulsando teclas para detectar fugas de memoria.

### Estructura

```text
servidor/src/        Servidor: rutas, emparejamiento, motor, datos y certificados
servidor/web/        Panel de la tablet y ventana del PC
servidor/test/       Pruebas
servidor/scripts/    Instalable, AutoHotkey, icono y capturas
servidor/instalador/ Instalador, bandeja y ayudante de AutoHotkey
maqueta/             Maqueta de la fase 0 (ver docs/maqueta.md)
docs/                Especificación, tareas, decisiones y hoja de ruta
recursos/            Logo
```

El trabajo se organiza por fichas. Cada tarea tiene la suya en [docs/tareas](docs/tareas/), con sus criterios de aceptación. Las instrucciones para agentes de IA están en [CLAUDE.md](CLAUDE.md).

## Versiones y hoja de ruta

La versión actual es la [0.8.7](https://github.com/andreszambranalinares-stack/Compas/releases/tag/v0.8.7). El historial completo está en [CHANGELOG.md](CHANGELOG.md) y los instalables en [Releases](https://github.com/andreszambranalinares-stack/Compas/releases).

Trabajo en curso, la tanda de widgets (fichas 16 a 21, versiones 0.8.8 a 0.8.13):

- [ ] Teclas de varios tamaños: 1x1, 2x1, 1x2 y 2x2 ([ficha 16](docs/tareas/16-teclas-de-varios-tamanos.md)).
- [ ] Mando multimedia con portada, progreso y botones ([ficha 17](docs/tareas/17-mando-multimedia.md)).
- [ ] Volumen y micrófono con deslizador ([ficha 18](docs/tareas/18-volumen-y-micro.md)).
- [ ] Modelos de widget: número, barra, gráfica o reloj de agujas ([ficha 19](docs/tareas/19-modelos-de-widget.md)).
- [ ] El tiempo: temperatura y estado del cielo ([ficha 20](docs/tareas/20-el-tiempo.md)).
- [ ] Plantillas de widgets y temporizador ([ficha 21](docs/tareas/21-plantillas-de-widgets.md)).

Ideas sin ficha: volumen por app, cambio de lista según la app activa y cambio de salida de sonido entre altavoces y auriculares. La lista completa está en la [hoja de ruta](docs/hoja-de-ruta.md).

## Licencia y créditos

Compás se publica con [licencia MIT](LICENSE). Usa estos proyectos, cada uno con su licencia:

- [AutoHotkey v2](https://www.autohotkey.com) (GPL-2.0), incluido sin cambios en el instalable junto a su licencia.
- [Node.js](https://nodejs.org) (MIT), [Fastify](https://fastify.dev) (MIT), [Zod](https://zod.dev) (MIT), [sharp](https://sharp.pixelplumbing.com) (Apache-2.0) y [node-forge](https://github.com/digitalbazaar/forge) (BSD-3-Clause o GPL-2.0).
- [Lucide](https://lucide.dev) (ISC) y [Simple Icons](https://simpleicons.org) (CC0). Los logos son marcas de sus dueños.
- Fuentes [Atkinson Hyperlegible](https://www.brailleinstitute.org/freefont/) y [Barlow Semi Condensed](https://github.com/jpt/barlow) (OFL-1.1).
