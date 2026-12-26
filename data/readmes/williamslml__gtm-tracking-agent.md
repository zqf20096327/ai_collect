# GTM Tracking Agent

Plugin de Claude Code para trabajar con Google Tag Manager y GA4. Audita contenedores, crea tags, triggers y variables, los prueba en el sitio con un navegador, prepara la versión y compara lo publicado con lo que llega a GA4.

**No publica ni revierte.** Eso lo hace una persona en [Google Tag Manager](https://tagmanager.google.com).

## Requisitos

- Windows.
- Claude Code 2.1.323 o posterior.
- Node 22 o posterior.
- Microsoft Edge o Google Chrome. El plugin no descarga navegadores.
- Una cuenta de Google con permiso **Aprobar** en el contenedor: crear versiones, que el QA necesita, no alcanza con **Editar**. Para usar GA4, también acceso de lectura a su propiedad.
- Opcional: Google Drive para computadoras, para tener las notas en Drive.

La conexión con Google pasa por los servidores MCP de [Stape](https://stape.io), un tercero. Lee [qué implica](docs/SECURITY.md#la-conexión-con-stape) antes de conectar una cuenta.

## Instalar

En Claude Code:

```
/plugin marketplace add williamslml/gtm-tracking-agent
/plugin install gtm-tracking@gtm-tracking-agent
/reload-plugins
```

## Primer uso

1. Ejecuta `/gtm-tracking:setup`. Revisa el equipo, abre tu navegador para autorizar Tag Manager y Analytics con la misma cuenta de Google, propone una carpeta para las notas y registra tu primera propiedad.
2. Ejecuta `/gtm-tracking:audit` para saber cómo está el contenedor.
3. Pide un cambio con tus palabras o usa `/gtm-tracking:create`.

Antes del primer cambio en cada contenedor, confirmas en un diálogo la cuenta y el contenedor.

## Comandos

| Comando | Para qué sirve |
|---|---|
| `/gtm-tracking:setup` | Conectar, registrar propiedades y revisar que todo funcione. |
| `/gtm-tracking:audit` | Auditar un contenedor sin modificarlo. |
| `/gtm-tracking:create` | Crear, cambiar o corregir la medición de un evento. |
| `/gtm-tracking:qa` | Probar en el sitio lo que está pendiente o ya publicado. |
| `/gtm-tracking:release` | Revisar los cambios y preparar la versión que publica una persona. También explica cómo revertir. |
| `/gtm-tracking:catalog` | Consultar, documentar y exportar los eventos publicados. |
| `/gtm-tracking:monitor` | Ver si los eventos que elegiste vigilar llegan a GA4. |

También puedes pedir lo mismo sin comandos.

## Dónde quedan los datos

- **Notas** (propiedades, roles, Knowledge, catálogo de eventos, eventos que vigilas e informes): solo archivos `.md`, en la carpeta que elijas, normalmente en Google Drive.
- **Datos locales** (acceso cifrado, pendientes, resultados de QA, consentimientos y evidencias): `%USERPROFILE%\.claude\plugins\data\gtm-tracking-gtm-tracking-agent`.
- **Lo publicado y las métricas** no se guardan: se leen de GTM y de GA4 cada vez.

Mientras no elijas una carpeta, las notas están en los datos locales y se borran con ellos. Detalle en [docs/DATA.md](docs/DATA.md).

## Actualizar

```
claude plugin update gtm-tracking@gtm-tracking-agent
```

Después ejecuta `/reload-plugins` en Claude Code. La actualización automática viene apagada en los marketplaces de terceros; se activa en `/plugin`, pestaña **Marketplaces**.

## Programar una revisión diaria

El plugin no programa nada por su cuenta. Para que Claude revise los datos cada día:

1. En la app de Claude para escritorio, abre **Code** y luego **Scheduled** (o **Routines**).
2. Crea una tarea **solo en este equipo** (**Only on this computer** o **Local**). Las tareas en la nube no llegan a tu conexión, que está guardada aquí.
3. En las instrucciones escribe, por ejemplo: `Ejecuta /gtm-tracking:monitor para todas las propiedades y resume solo lo que necesita atención. No cambies nada.`
4. Elige una carpeta, el horario diario y el modo de permisos. Ejecútala una vez a mano para ver si pide algún permiso.

Solo corre con la app abierta y el equipo encendido; si está suspendido a esa hora, se omite. GA4 puede tardar hasta 48 horas en procesar un día, así que la revisión compara hasta el último día completo.

## Desinstalar

| Orden | Qué pasa |
|---|---|
| `claude plugin uninstall gtm-tracking@gtm-tracking-agent` | Quita el plugin y **borra los datos locales**: acceso, pendientes, resultados de QA, consentimientos, evidencias y las notas que no estén en otra carpeta. |
| `claude plugin uninstall gtm-tracking@gtm-tracking-agent --keep-data` | Quita el plugin y conserva los datos locales. |

La carpeta de notas que elegiste y los contenedores de GTM no cambian. Para retirar también el permiso de Google, entra a [tus conexiones](https://myaccount.google.com/connections).

## Si vienes de la app de escritorio

- Sus datos no se importan ni se borran. Siguen en `%LOCALAPPDATA%\GTM Tracking Agent` y `%APPDATA%\GTM Tracking Agent`, o en carpetas llamadas `Relay` si nunca se actualizó el nombre.
- Conecta tu cuenta y registra las propiedades otra vez con `/gtm-tracking:setup`.
- **No apagues los Workers de Cloudflare anteriores.** Los sitios que cargan el SDK desde ellos dejarían de medir. Migra cada propiedad, publica la versión y comprueba el sitio. Apágalos solo cuando todos estén revisados. Pasos en [docs/SDK_RELEASE.md](docs/SDK_RELEASE.md#migrar-los-sitios-de-la-app-anterior).

## Documentación

- [Arquitectura](docs/ARCHITECTURE.md) y [herramientas MCP](docs/API.md)
- [Seguridad](docs/SECURITY.md) y [datos](docs/DATA.md)
- [Desarrollo](docs/DEVELOPMENT.md), [pruebas](docs/TESTING.md) y [convenciones](docs/CONVENTIONS.md)
- [SDK de tracking](sdk/README.md) y [su publicación](docs/SDK_RELEASE.md)
- [Pendientes](ROADMAP.md)

Licencia [MIT](LICENSE).
