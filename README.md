# ScrollSweep

Scrolls a web page and analyses each screen with `nvidia/Nemotron-3.5-Super-VL`
on Nebius Token Factory. Modes: `bugs`, `notes`, `stocks`.

## Setup

    pip install -r requirements.txt
    playwright install --with-deps chromium
    export NEBIUS_API_KEY=your-key

## Run

Desktop, with the Ctrl+Alt+S hotkey:

    python scrollsweep.py https://example.com --mode bugs

Codespaces or a server, no hotkey:

    python scrollsweep.py https://example.com --mode bugs --now

Screenshots are sent to Token Factory, so avoid private pages.
