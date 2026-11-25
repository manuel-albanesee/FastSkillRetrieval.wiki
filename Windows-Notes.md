# Windows notes

Snapshots are stored under `packages/<24 hex>/<64 hex>/<file>`. With the default 260-character `MAX_PATH` a long state directory can break publication, so the registry fails early with `policy_denied` / `state_path_too_long`. Use a short state path such as `C:/fsr`.