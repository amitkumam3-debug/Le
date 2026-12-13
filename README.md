# MASHUKAURA — BR EVO Dashboard

## Requirements
- Python 3.13 (the bundled `dashboard_server.pyc` was compiled for CPython 3.13)
- Internet access for installing Python packages and connecting to the configured game services

## Install (Termux)
```bash
pkg update
pkg install python unzip -y
cd /storage/emulated/0/MASHUKAURA/MASHUKAURA
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python app.py
```

If Android storage is not accessible yet, run `termux-setup-storage` once and allow access.

Keep `app.py`, `dashboard_server.pyc`, `br_evo_game.py`, `message_ids.py`, the protobuf files, JSON settings, and `templates/` together in this folder.

## Notes
- `dashboard_server.pyc` is a Python 3.13 compiled module. It is intentionally included because the original project archive did not contain its Python source file.
- First startup may require valid account/configuration data and working network access. Runtime behavior against external services cannot be guaranteed by a local syntax/import check.

## BR EVO Match Manager (manual administration)

This add-on manages BR EVO match schedules, player lists, statuses, and result notes. It does **not** automate in-game play, exploit game protocols, or farm XP.

Run separately from the game client/dashboard:

```bash
export MATCH_MANAGER_TOKEN='choose-a-long-private-token'
python match_manager.py
```

Open `http://127.0.0.1:8765`. Enter the token in the page if configured. Keep the service on localhost unless you have secured your hosting/network.
