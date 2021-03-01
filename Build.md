# Any platform

- `git clone https://github.com/sauraen/seq64`, or download the source tree using the GitHub web interface

# Linux or WSL

## Prerequisites

For WSL or Linux command-line version only, the only prerequisites are `build-essential` and modern CMake (>= 3.12) (which itself depends on `libssl-dev`). The version of CMake in the Debian repos is several years old, so you'll need to get CMake from [http://cmake.org].

For the GUI version, you will also need `libcurl` (`libcurl4-gnutls-dev`), `webkit2gtk-4.0` (`libwebkit2gtk-4.0-dev`), `gtk+-x11-3.0` (`libgtk-3-dev`), `alsa` (`libasound2-dev`), and `freetype2` (`libfreetype6-dev`).

## Buildings

- `cd` to the repo
- `mkdir build`
- `cd build`
- `cmake ..`
- `make -j8` (or however many cores your CPU has)
- `./seq64_console` or `./seq64_gui_artefacts/RelWithDebInfo/seq64_gui`

