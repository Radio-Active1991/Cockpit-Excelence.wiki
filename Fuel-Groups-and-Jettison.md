# Tank groups, drop tanks & jettison

The separate Aircraft groups tab contains fuel-tank groups and hardpoint jettison groups. They apply to every display on this aircraft and are saved in its cockpit layout, independently of any individual MFD.

Fuel groups: create and name a group under Tank groups, then select individual tanks, for example several cells in the left wing. The Tank groups data-source category supplies mass (fuel mass), capacity (capacity as fuel mass), percent (fill level), count (present tanks) and missing (absent members). Fill level is total mass divided by total capacity, not an average of individual percentages. Value, Bar, Round and LED widgets can use these sources. The Fuel widget's Fuel list setting selects existing fuel systems, individual tanks, groups, or groups plus ungrouped tanks. Grouping does not alter pipes, pumps or fuel routing.

Absent or jettisoned tanks leave the sum and are reported as missing. Unknown measurements keep the corresponding total unknown; with no tanks present, mass is 0 and percentage is unknown. Groups retain stable internal source IDs when renamed. Deleting and recreating a group produces a new source. A tank may belong to several analysis groups if needed; those groups are evaluated independently.

Stock drop tanks appear in the Stores list and aircraft diagram as TANK, quantity 1 while installed. An empty fuel tank remains installed. Only after jettison does its station become empty and follow the existing empty-station visibility rules. Station aliases and the Stores widget's visual station grouping remain available.

Hardpoints: each stock hardpoint menu provides Jettison group number (0 = none). The same positive number, such as 2, forms a release group. 0 or an empty field clears the assignment. The global Hardpoint groups view edits all assignments together. Use whole group numbers from 1 to 9999. These release groups are separate from the purely visual station groups in the Stores widget.

For an MFD/menu/bezel button or input binding, choose the Jettison hardpoints action and select a group or individual hardpoint. Physical buttons and switches can choose the corresponding Hardpoints source under Aircraft system output. On, Toggle or Set above 0.5 requests release; Off and returning to 0 do nothing. Readback 1 means requested, including a pending stock delay. Repeated requests cannot release the same hardpoint again.

Commands run only in flight through the native hardpoint/Connector implementation. Flyout's configured release delay and force apply; the hardpoint and its attached parts separate. Nothing is released in the hangar. The native inventory refreshes periodically, so the display may briefly lag detachment.

Save the cockpit layout and also save the aircraft in Flyout after editing it. Assignments use part ID plus part definition. Deleted, replaced or renumbered parts may need reassignment; labels alone never rebind them. Remove missing entries in the global tab. Save as default excludes aircraft-specific tank and hardpoint assignments.
