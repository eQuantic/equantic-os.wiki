# Contribuir

> 🌐 Esta página en: [English](Contributing) · [Português](Contributing-pt-BR) · **Español** · [Français](Contributing-fr) · [Deutsch](Contributing-de)

Cómo llega un cambio a eQuanticOS, del issue al merge. Las reglas en sí son la sección Workflow del
[CLAUDE.md](https://github.com/eQuantic/equantic-os/blob/main/CLAUDE.md) del repositorio, el mismo
texto que [AGENTS.md](https://github.com/eQuantic/equantic-os/blob/main/AGENTS.md); las personas y los
agentes siguen las mismas, y las herramientas comprueban la mayoría.

## El tablero

El trabajo está en el [tablero de eQuanticOS](https://github.com/orgs/eQuantic/projects/18): épicas
(The desktop, Reference hardware, Releases, The toolchain, Engineering workflow) y, debajo de ellas,
features, stories, tasks y bugs. Todo cambio parte de un issue de ahí.

- **Tomar un issue** es asignártelo y pasarlo a In progress. Uno que ya está In progress es de otra
  persona; uno con la etiqueta `good first issue` se reserva para una primera contribución.
- **Crear un issue** se hace con `scripts/new-issue.py`, que lo crea entero o no lo crea: su tipo, la
  épica o la feature a la que pertenece y sus puntos (1, 2, 3, 5, 8 o 13; lo más grande se divide), o
  la prioridad de una épica. Lo pone en el tablero y lo vuelve a leer.

```bash
python3 scripts/new-issue.py --type Task --parent 22 --points 3 --title 'What it delivers' --body-file body.md
```

- **El estado se mueve con el trabajo:** In progress cuando empieza la rama, In review cuando se abre
  el pull request, Done cuando se fusiona. `python3 scripts/roadmap.py` informa de las fechas del
  tablero y de la previsión del resto.

## Ramas y commits

- **Una rama por cambio**, `<type>/<slug>`, en un worktree propio: `feat/clients-draw-with-egl`,
  `fix/the-initrd-finds-its-partitions`. Los tipos son `feat`, `fix`, `chore`, `refactor`, `docs`,
  `test`, `ci`, `perf` y `build`. Nada va directamente a `main`.
- **Los commits** en inglés, `emoji type: description`: ✨ feat · 🐛 fix · 📝 docs · ♻️ refactor ·
  ✅ test · 🔧 chore · 👷 ci · ⚡ perf · 📦 build · 💄 style.
- **Sin atribución de ninguna herramienta** en un commit ni en un pull request: ni coautoría de un
  asistente, ni enlace de sesión, ni línea de "generated with". CI lee cada mensaje de commit y falla
  ante uno.

## Pull requests

1. **Demuéstralo.** Cada imagen a la que el cambio puede llegar pasa `./eqos test <image>` en la rama
   ([Pruebas](Testing-es)). La Proof del pull request nombra las imágenes y lo que imprimieron.
2. **Revísalo tú mismo y luego ábrelo.** El título se convierte en el asunto del commit squash, el
   cuerpo sigue la plantilla y dice `Closes #N`.
3. **Copilot lo revisa**, tres rondas como máximo: un defecto se corrige y se demuestra y gana otra
   ronda; un nit se corrige o se registra; un hallazgo equivocado se responde con lo que lo muestra.
   Cuando Copilot no puede ejecutarse, una revisión secundaria ocupa su lugar en la máquina del
   mantenedor.
4. **Se fusiona por squash** cuando CI está en verde y está aprobado. Los pull requests del propietario
   los aprueba un workflow que comprueba que cada commit es del propietario; el de un colaborador
   espera la revisión del propietario.

CI se ejecuta en GitHub Actions en cada pull request:

| Job | Qué comprueba |
|---|---|
| `commit-messages` | ningún mensaje de commit lleva la atribución ni restos de una herramienta |
| `workflow-section` | `CLAUDE.md` y `AGENTS.md` llevan la misma sección Workflow |
| `openspec` | cada cambio y cada spec de OpenSpec se valida en modo estricto |
| `forge` | forge compila con sus dependencias fijadas |
| `roadmap` | la aritmética de los scripts del tablero |
| `scripts` | cada script de shell se analiza sin errores, y los hooks de sesión siguen discriminando |

Los boots todavía no se ejecutan ahí ([#24](https://github.com/eQuantic/equantic-os/issues/24)):
mientras tanto, los ejecuta el autor.

## Especificaciones

Un cambio que crea o modifica un comportamiento empieza con una propuesta de OpenSpec en el mismo pull
request (`/opsx:propose` en Claude Code), bajo `openspec/changes/`, y se archiva antes del merge con
`openspec archive <change> --yes`, que escribe sus requisitos en `openspec/specs/`. Así las specs de
`main` siempre coinciden con el código de `main`. Una capacidad recibe su spec la primera vez que un
cambio la toca. La CLI se fija con `tools/openspec/package-lock.json` y se ejecuta mediante
`scripts/openspec.sh`.

## Estado del arte

Antes de que un diseño fije un mecanismo, pregunta primero qué ofrece ya el proyecto upstream
(systemd, Mesa, Smithay, las especificaciones del UAPI group) y lo usa, salvo que diga por qué no.
Después pregunta cómo lo resuelve Fedora, la distribución de referencia, y lee cómo lo construyeron
Fedora, Debian y Ubuntu, y los pares más cercanos a eQuanticOS en esa área, en su documentación y en
su código fuente. [docs/PRIOR-ART.md](https://github.com/eQuantic/equantic-os/blob/main/docs/PRIOR-ART.md) los enumera área por área, con los archivos que leer:

| Área | Los pares más cercanos |
|---|---|
| El build y la toolchain | Buildroot, Yocto, Arch, NixOS, Alpine |
| Arranque, disposición del disco, actualizaciones, confianza, primer arranque | GNOME OS, Fedora Silverblue, CoreOS y bootc, ChromeOS, SteamOS, Ubuntu Core |
| Gráficos, el compositor y el shell, entrada, texto, sesiones | GNOME Shell y Mutter, KWin, cosmic-comp, niri, wlroots y Sway; macOS es la vara de calidad |
| Red | las elecciones de las tres distribuciones, y lo que entregan los pares de arriba |

El diseño, el `design.md` de un cambio de OpenSpec, se abre con una sección Prior art: qué hace cada
uno, por qué, y qué hace eQuanticOS mejor o de otra manera. Solo se toma la idea, nunca el código:
eQuanticOS es MIT y la mayor parte de lo que estas distribuciones publican es GPL, así que los flags
de configure que pasa un `.spec` son un hecho que podemos usar, mientras que un parche, un script o un
archivo de unit copiado trae otra licencia.

## La wiki

La documentación se mueve con el cambio. Una página cambia en los cinco idiomas, en un solo commit en
una rama del repositorio de la wiki con exactamente el nombre de la rama del pull request, y esa rama
se fusiona en el master de la wiki cuando el pull request se fusiona. El apartado
[Para colaboradores](Home-es#para-colaboradores) de Inicio cuenta cómo se organizan las páginas y sus
traducciones.

## Sesiones

Las sesiones de Claude Code parten del `.claude/settings.json` del repositorio: toda atribución
desactivada, y hooks que ponen la CLI de OpenSpec fijada en el PATH, rechazan una rama con nombre
fuera de la convención y rechazan un issue creado de cualquier forma que no sea
`scripts/new-issue.py`. En un contenedor en la nube, el hook de inicio también establece la identidad
git del propietario y desactiva la firma.

## Gobernanza y seguridad

[GOVERNANCE.md](https://github.com/eQuantic/equantic-os/blob/main/GOVERNANCE.md) dice quién decide y
cómo. Una vulnerabilidad se comunica en privado, como dice
[SECURITY.md](https://github.com/eQuantic/equantic-os/blob/main/SECURITY.md), nunca en un issue
público.
