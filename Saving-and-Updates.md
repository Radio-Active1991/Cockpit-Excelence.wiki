# Saving & updates

Cockpit layouts are stored with the aircraft: Craft/<aircraft folder>/FlyoutMFD/layout.json. Technical DLL/part identities and schema remain stable for compatibility. Keep existing layouts and aircraft when updating; do not delete the JSON or rebuild your design from scratch.

Save in the cockpit editor stores pages, widgets and bindings. Also use Flyout's normal aircraft save for placement, physical size and newly created axes. Stock-menu edits save the cockpit layout after a short delay and mark the aircraft changed.

Before the first save with a new mod version, the existing layout is preserved as a before-<version> snapshot; a .bak may also be present. A readable backup is attempted after load failure. A damaged original is not silently replaced with an empty layout; recovery saves may create a recovered file.

Save as default creates a template; it does not replace backing up the aircraft folder. Global editor preferences are separate in UserData/FlyoutMFD/editor-settings.json. If a part appears to lose its page, check aircraft/part selection and fixed/allowed pages before resetting anything.

0.3.9.2 can automatically clean old orphan display entries in the hangar. Other actual mod displays must be present in the settled inventory, and the entry must remain absent across consecutive checks for at least eight seconds. Manual displays, empty/unsettled inventories and flight damage do not trigger this automatic cleanup. Disable the option in Settings > Performance if desired. The Displays tab retains Remove missing display entries for explicit cleanup. Shared pages remain available. The first save with the new release preserves the existing layout as a version snapshot.

Since internal.5 hidden HUD knobs and the hideable lower UFC panel are also stored in the part's own aircraft metadata. Newer explicit preferences take precedence; old parts without these fields do not overwrite the layout selection. The selected HUD field of view is also retained for the physical HUD part. Save both the cockpit layout and aircraft after edits.
