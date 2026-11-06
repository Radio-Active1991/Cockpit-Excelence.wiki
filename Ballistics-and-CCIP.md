# Ballistic files and CCIP

Enable persistent ballistic caching under HUD / Weapons. A readable JSON file is stored per weapon name, type and variant under UserData/FlyoutMFD/Ballistics in the game installation. Filenames also contain a short identity key so different calibers do not borrow each other's data.

Files store weapon parameters such as muzzle velocity, mass, area/drag coefficient and rocket thrust/burn duration. Aircraft velocity, gravity direction, wind and the current density needed by rocket calculations still come from the running flight. A file is not a prerecorded trajectory replayed under different flight conditions.

When Flyout has not supplied initial parameters, matching valid files can be used immediately. Complete new native values update the corresponding file. Changed records are flushed in batches within about 30 seconds or on exit; unchanged values do not cause repeated writes. Previous records receive a .bak backup.

Reload ballistic files rereads saved or edited files. Relearn installed weapons suppresses old fallback values until complete live data arrives, while keeping the existing files. Valid native values take precedence; automatic updating can be disabled. A completely unknown weapon without parameters or a file still needs an initial valid measurement. Damaged or mismatched files cannot fabricate a solution. The cache neither changes nor fires a weapon.
