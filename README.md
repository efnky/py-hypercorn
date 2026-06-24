# py-hypercorn 🔴

FastAPI served by **hypercorn** (an alternative ASGI server), via a Procfile.

## Expected on deploy
**Verify — start/port may not be recognised.** The platform has a regex for
`uvicorn ... port=N` but hypercorn is a different ASGI server with different
flags (`--bind host:port`). The Procfile defines the start, so it may still run;
but the **port inference** may not understand `hypercorn ... --bind` → wrong
port / no healthy upstream. Verify whether hypercorn's start and port are
recognised.

## Run
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
hypercorn main:app --bind 0.0.0.0:8000
```
