# framestamp

A test pattern with gamelike movement, for checking that a streamed picture is correct.

Each frame has its number stamped in the top left, and looks the same every time it's drawn. A client that decodes
frame 4127 can draw frame 4127 itself and compare the two, which catches corruption the decoder doesn't report.
[gamestream-test-client](https://github.com/porkloin/gamestream-test-client) does this with `--check-picture`, and
[moonshine-test-headless](https://github.com/porkloin/moonshine-test-headless) streams it as a workload.

    framestamp --fullscreen                 # the whole scene
    framestamp --mode static                # only the stamp changes
    framestamp --mode region                # one sprite over a still background
    framestamp --dump-frame 330 --out f.ppm # one frame, drawn without a window

`framestamp --help` for the rest. Q quits.

## Modes

| Mode | What moves |
|---|---|
| `full` (default) | A camera that pans, turns fast, stops and pans again; hills in parallax; six sprites; a burst of particles; a cut to a new scene every 600 frames |
| `region` | One sprite crossing a still background |
| `static` | Only the stamp |

A HUD bar along the bottom never moves. [PATTERN.md](PATTERN.md) has the exact definition.

`--log PATH` writes a line of JSON with the mode and size when it starts, and again whenever the size changes:

    {"event":"size","mode":"full","width":1920,"height":1080,"frame":0,"unix_us":1793728374923981}

## Prereqs

- Vulkan 1.3
- A compositor offering an 8-bit UNORM swapchain (any does)

## Installing

On Linux, grab the release tarball, check it against its checksum, and put the binary in `~/.local/bin`:

    name=framestamp-linux-$(uname -m)
    curl -fLO https://github.com/porkloin/framestamp/releases/latest/download/$name.tar.gz
    curl -fLO https://github.com/porkloin/framestamp/releases/latest/download/SHA256SUMS
    sha256sum -c --ignore-missing SHA256SUMS
    tar xzf $name.tar.gz
    install -Dm755 $name/framestamp ~/.local/bin/framestamp

Or with Homebrew:

    brew install porkloin/tap/framestamp

Note: on older Linux distros where Homebrew uses its own glibc, it may not be able to load your GPU
driver. In that case, use a binary from the [releases page](https://github.com/porkloin/framestamp/releases) instead.

## Building

    cargo build --release

The shaders' SPIR-V is committed. After changing a shader, run `shaders/build.sh` (needs `glslc`).

## License

GPL-3.0-or-later
