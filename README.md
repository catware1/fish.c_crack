# fish.c

**анимированный аквариум на С.**

<p align="center">
  <img src="assets/demo.gif" alt="fish.c aquarium demo" width="800">
</p>

`fish.c` - псевдографическая симуляция аквариума написанная на С. анимированный аквариум, с анимированными рыбками, похавать, и собственной системой рендеринга.

без фреймворков для GUI, тяжёлых зависимостей, ненужных абстракций. просто С, терминал, и маленькая подводная жизнь.

---

## Features

- **анимированный аквариум** - рыбки двигаются в реальном времени.
- **поведение рыбов** - автономное двигаться и взаимодействие со средой.
- **покормить** - рыбки подплывают если вы их покормите.
- **неестественная регуляция популяции видов царства подводных** - спавнить рыбов или гасить существующих.
- **собственный движок рендеринга** - рендеринг на фреймбуфере с альфа смешиванием и слоёвой композицией.
- **субпиксельный рендеринг** - улучшенный визуал используя хитрые символы Юникода.
- **дифференциальный рендеринг** - перерисовывает только изменения в кадре чтобы сократить количество выхлопа.
- **цветовые палитры** - различные визуальные темы. See [assets](assets) for screenshots.
- **Kitty графика (опционально)** - in a local terminal that speaks the kitty graphics protocol (kitty, Ghostty, ...) the water is sent as an image through shared memory and only the text stays text: the terminal has much less to parse. Detected automatically (`-g auto`); everywhere else - ssh, tmux, other terminals - the half-block renderer is used as before. The image is scaled by fish itself to exactly the window's pixels (terminals stretch smaller images with a smooth filter, which blurs pixel art); if your terminal does not report its cell size, tell fish with `FISH_CELL_SIZE=10x21 ./build/fish`. When the terminal agrees to read plain files from your runtime directory (it is asked at start-up), the frames are rewritten **in place** in a ring of three files and only the pixels that changed are touched, which is several times cheaper than a new shared-memory object per frame; otherwise shared memory is used.
- **лёгкий** - маленький бинарник с минимальными runtime зависимостями.
- **интегрированный терминал** - запускает интерактивную `$SHELL` сессию внутри прозрачной терминал панели отрисовываемой поверх аквариума. поддерживает псевдо-terminal communication, ANSI escape последовательности, скролл и анимацию слоем ниже.
- **репак бай КроJIик** - вплоть до 8192 рыбов

## требования

- Linux или другая POSIX-совместимая среда.
- терминал с поддержкой ANSI escape последовательностей.
- компилятор С с поддержкой GNU C11.
- GNU Make.
- стандартная библиотека С и `libm`.

## сборка

клонируйте реп:
```bash
git clone https://github.com/catware1/fish.c_crack
cd fish.c_crack
```

соберите:

```bash
make
```

запустите аквариум:

```bash
make run
```

ну или бинарь напрямую:

```bash
./build/fish
```

## цели сборщика

| Target | Description |
|---|---|
| `make` | собрать бинарь |
| `make all` | Build the бинарь |
| `make run` | собрать и запустить |
| `make debug` | собрать с AddressSanitizer и UndefinedBehaviorSanitizer |
| `make install` | ширнуться |
| `make uninstall` | удалить бинарь |
| `make clean` | почистить артефакты сборки |
| `make help` | показать цели сборщика |

### конфигурация сборки

есть несколько параметров сборки:

| переменная | дефолт | описание |
|---|---|---|
| `CC` | `gcc` | компилятор С |
| `CFLAGS` | `-O2 -pipe` | флаги компилятора |
| `LDFLAGS` | — | флаги линковщика |
| `LDLIBS` | `-lm` | дополнительные библиотеки |
| `BUILD_DIR` | `build` | каталог сборки |
| `PREFIX` | `/usr/local` | префикс установки |
| `DESTDIR` | — | Staging directory |
| `ARGS` | — | Runtime arguments |

например, сборка с кончеными оптимизациями:

```bash
make CFLAGS="-O3 -march=native -pipe -ffast-math -flto=auto -march=native"
```

установка в staging directory:

```bash
make install DESTDIR=/tmp/fish-root
```

## управление

### клавиатура

| клавиша | действие |
|---|---|
| `Space` | покормить |
| `F` / `f` | пустить рыбов |
| `K` / `k` | ...на мясо |
| `T` / `t` | сменить тему |
| `B` / `b` | дунуть |
| `S` / `s` | терминал |
| `F12` / `Ctrl-]` | скрыть терминал |
| `Shift-PgUp` / `Shift-PgDn` | полистать |
| `Q` / `q` | выйти |

### Mouse

| Input | Action |
|---|---|
| Left click | Drop food at the cursor position |
| Right click | Remove a fish at the cursor position |

## Integrated terminal

`fish.c` features a built-in terminal emulator that allows users to interact with their system shell without leaving the aquarium.

Press `S` / `s` to open the terminal panel. On its first activation, the application spawns the user's `$SHELL` inside a pseudo-terminal (PTY). Subsequent activations show or hide the existing session without terminating it.

Unlike a conventional shell launcher, the integrated terminal does not suspend the aquarium simulation. Fish continue swimming, environmental animations remain active, and the terminal is rendered as a translucent overlay above the underwater scene.

### Terminal capabilities

The built-in terminal emulator implements a subset of the xterm terminal specification, including:

- Pseudo-terminal (PTY) communication.
- ANSI escape sequence processing.
- 16/256-color terminal rendering.
- Cursor positioning and visibility.
- Scrolling regions.
- Alternate screen buffer support.
- Scrollback history.
- Mouse wheel and keyboard-based history navigation.
- Terminal resizing.
- Transparent panel compositing over the aquarium.

### Interaction

- `S` / `s` - Show or hide the terminal panel.
- `F12` / `Ctrl-]` - Hide the terminal panel.
- `Shift-PgUp` / `Shift-PgDn` - Scroll through terminal history.
- Mouse wheel - Navigate terminal history when the panel is visible.

The shell process remains alive while the terminal panel is hidden. It terminates when the shell exits or the aquarium shuts down.

The implementation relies on POSIX pseudo-terminals and process management, with no external terminal emulation libraries or additional runtime dependencies.

## Under the hood

The project is designed around a custom terminal rendering pipeline rather than relying on a third-party graphics library.

Its rendering architecture includes:

- Framebuffer-based drawing.
- Layer compositing.
- Alpha blending.
- Subpixel-level rendering.
- Frame differencing to minimize terminal updates.
- Time-based animation and frame pacing.
- PTY-based process management.
- Embedded terminal emulator.
- Layered terminal compositing.
- Independent shell lifecycle.

The goal is to keep rendering efficient while maintaining smooth animation and a visually interesting aquarium.

## Dependencies

The project deliberately keeps its runtime dependency footprint small.


The resulting executable links against:

- `libc`
- `libm`

The integrated terminal uses native POSIX interfaces for pseudo-terminal creation, process management, and terminal I/O.

No external terminal emulation libraries are required.

## License

See [LICENSE](LICENSE) for licensing information.

---

**Made with C, curiosity, and an unreasonable amount of attention to terminal rendering.**
