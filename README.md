## Features

    - Many apps and games
    - Clean MacOS(ish) style UI
    - Cloaking
    - Fast speeds
    - Easy to deploy
    - A terminal

# Deployment

## From Codespace

1. Go to Code > Codespaces > Create a codespace on main
2. Go to the Terminal tab at the bottom and run 
```python
python -m http.server 5000
```
3. Go to the Ports tab and click the the link under Forwarded Address

## From downloads
1. Go to Code > Local > Download ZIP > you can handle it from there

## Terminal demo

Open [`pages/terminal.html`](pages/terminal.html) and run `help` to see the available commands. Python runs in Pyodide with an isolated virtual filesystem; it cannot access host files or execute operating-system commands. Packages from the embedded Pyodide index can be installed when the browser can reach the official CDN. Matplotlib plots and supported PNG images display inline.
