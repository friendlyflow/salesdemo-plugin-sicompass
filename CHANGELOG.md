# Changelog

## 0.3.4

- Dependencies updated.

## 0.3.3

- On Windows the plugin needs no Visual C++ Redistributable any more: the C runtime is built into it.
- Dependencies updated.

## 0.3.2

- Its rows use the app's markup.
- Needs sicompass 0.2.4.
- Intel macs are not built any more.

## 0.3.1

- Maintenance release. Nothing changes in the plugin itself.

## 0.3.0

The sales demo is a program of its own now, instead of a sandboxed WebAssembly
component. Sicompass starts it and talks to it, one per tab, and it runs with your
rights. It asks for no access at all: it reads only the files it ships with.

- One build for each of Linux (x86_64 and arm64, static), macOS (Apple Silicon and
  Intel) and Windows.
- Needs a Sicompass that runs plugin programs. An older Sicompass keeps the 0.2
  version it has.
