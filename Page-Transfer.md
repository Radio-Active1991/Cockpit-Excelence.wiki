# Exporting & importing pages

Under Pages choose Export / import pages. Export current page writes a .ccpage.json file into UserData/FlyoutMFD/Pages in the game directory. Include linked pages follows connected pages, handling cycles once. Styling, widgets and currently effective page/display button overrides are carried over.

In another aircraft choose Refresh, a file and import preview. Explicitly map listed native parts, axes, tank groups, jettison groups and target displays. Missing data receives unresolved references; unmapped control actions are disabled. Unmapped camera mounts are disabled, old Mi8 screen keys removed and station aliases cleared for reassignment. An accidentally equal part index must not operate an unrelated weapon, axis or station.

Import adds fresh page/widget IDs and rewrites internal page links while preserving existing pages. Limits are4 MB and64 pages per file,128 pages in the destination profile. Check mappings, warning sources and buttons, then save both layout and aircraft. A page file does not replace an aircraft and creates no native parts or axes.

External-content source IDs survive transfer; the producing mod must be available at the destination. Explicit stock FLIR pod bindings must be remapped like other parts. An unresolved pod disables its imported action. Custom GPS numbers travel with the action; shared navigation/UFC coordinates use the destination aircraft after import.
