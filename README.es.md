# Polydesk

[English](README.md) · **Español**

**Escritorios virtuales para Windows 11, inspirados en Dexpot.** Gratuito, en español e inglés.

Polydesk no usa los escritorios virtuales de Windows: tiene su propio motor, como Dexpot. Cada
escritorio es un conjunto de ventanas, y al cambiar de escritorio se ocultan las del que dejas y
aparecen las del de destino (también en la barra de tareas y en Alt+Tab).

## Descargar

Descarga la última versión en **[Releases](https://github.com/rboluda/Polydesk/releases/latest)**:

| Archivo | Para quién |
|---|---|
| `Polydesk.exe` | Equipos con el [runtime de escritorio de .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0) (si falta, Windows lo dice y ofrece descargarlo). Ocupa menos de 1 MB. |
| `Polydesk-autocontenido.exe` | Cualquier Windows 11, sin instalar nada más. Ocupa unos 75 MB. |

Al abrirlo, Polydesk ofrece instalarse para tu usuario (sin permisos de administrador), con
acceso directo en el menú Inicio y entrada en «Aplicaciones instaladas» para desinstalarlo.
También se puede usar sin instalar.

> Windows SmartScreen puede avisar de que es una aplicación desconocida, porque el ejecutable
> no está firmado. Pulsa «Más información» → «Ejecutar de todas formas».

Polydesk se **actualiza solo**: avisa cuando hay una versión nueva y la instala con un clic.

El programa está en el idioma de Windows (español o, si no, inglés); se puede cambiar en
Configuración → General.

## Qué hace

- Hasta 20 escritorios con nombre y fondo de pantalla propio.
- **Miniaturas de los escritorios en la barra de tareas**, como el paginador de Dexpot, con
  todos los monitores: clic para ir, rueda para el siguiente o el anterior, vista ampliada al
  pasar el ratón, y **arrastra una ventana de una miniatura a otra** para enviarla a ese escritorio.
- **Gestor visual** (`Alt+º`): todos los escritorios a pantalla completa; arrastra ventanas de
  uno a otro.
- **Todas las ventanas** (`Alt+Mayús+º`): las ventanas de todos los escritorios en cuadrícula,
  con búsqueda por título.
- **Reglas**: las ventanas de un programa (o con un título) van solas a un escritorio, o se
  muestran en todos.
- **Menú de ventana** (clic derecho o central en la barra de título, o `Alt+Mayús+Espacio`):
  enviar a otro escritorio, mostrar en todos, siempre encima, transparencia, minimizar,
  maximizar, cerrar y el menú propio del programa (también con Mayús + clic derecho).
- Cambiar de escritorio llevando el ratón al borde de la pantalla, incluso arrastrando una
  ventana para llevarla contigo.
- Transiciones (fundido o deslizamiento), iconos del escritorio ocultos en los escritorios que
  elijas y rueda del ratón sobre la barra de tareas.
- Atajos de teclado configurables, aviso en pantalla e icono en la bandeja con el número del
  escritorio.
- **Ninguna ventana se pierde**: al salir se muestran todas, y si Polydesk se cerrara de golpe,
  al volver a abrirlo recupera las que quedaron ocultas. Al reiniciarse (por una actualización, por
  ejemplo) cada ventana vuelve a su escritorio.

## Privacidad

**Ningún programa puede cambiarte de escritorio.** Si tienes el navegador con tu banco en el
escritorio 2, estás en el 1 y pinchas un enlace en el correo, el enlace se abre en ese navegador,
pero allí: Polydesk no se mueve y la ventana no llega a verse ni un instante (las ventanas ocultas
son invisibles). Un aviso discreto te dice qué programa y qué escritorio, nunca el título de la
ventana, y si lo pulsas vas tú. Todo se elige en Configuración → Privacidad, donde también se
pueden difuminar las miniaturas de los demás escritorios.

Si eres tú quien abre el programa (desde la barra de tareas, Inicio, el escritorio o el Explorador) y,
en vez de abrir otra ventana, saca la que tiene en otro escritorio, Polydesk la trae a donde estás.
También esto se puede cambiar.

## Atajos por defecto

| Acción | Atajo |
|---|---|
| Ir al escritorio 1…10 | `Alt+1` … `Alt+0` |
| Enviar la ventana activa al escritorio 1…10 | `Alt+Mayús+1` … `Alt+Mayús+0` |
| Escritorio siguiente / anterior | `Alt+AvPág` / `Alt+RePág` |
| Gestor visual / todas las ventanas | `Alt+º` / `Alt+Mayús+º` |
| Menú de Polydesk para la ventana activa | `Alt+Mayús+Espacio` |
| Fijar o soltar la ventana activa en todos los escritorios | `Alt+Mayús+P` |

`º` es la tecla a la izquierda del 1; en otros teclados, la que esté en ese sitio. Todo se
cambia en Configuración (icono de la bandeja → «Configuración…»).

## Ventanas de administrador

Windows no deja que un programa normal oculte ventanas de programas abiertos como administrador.
En Configuración → General, «Iniciar Polydesk con Windows» → «Como administrador, sin aviso»
hace que Polydesk arranque elevado en cada inicio de sesión (pide permiso una sola vez).

## Problemas y sugerencias

Puedes comunicarlos en [Issues](https://github.com/rboluda/Polydesk/issues).

## Licencia

Polydesk es gratuito, pero no es de código abierto. Consulta las condiciones de uso en
[LICENCIA.md](LICENCIA.md) ([in English](LICENSE.md)).
