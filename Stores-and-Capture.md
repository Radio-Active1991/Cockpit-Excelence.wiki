# Stores & outlines

Stores shows weapon/ammunition information. The stores diagram places stations on an aircraft outline. Auto fit adapts it to detected dimensions; station aliases, spacing and visibility are configurable.

Capture traces visible, readable airframe/wing meshes and excludes weapons. Unreadable meshes cannot be captured automatically. For these cases or a custom shape, manually edit Custom/Captured outline points: add, move or remove points and mirror left-to-right or right-to-left. The selected source half replaces the other; Undo restores the earlier outline.

Station label layout → StackedCharacters puts letters vertically. Adjust character spacing and the separate total gun-ammunition font size at the top right. Combine weapons into stations; matching group labels provide explicit grouping. Nearby identical weapons can optionally be grouped too.

Empty stations can remain visible, dim, show only labels/counts or disappear entirely. Unavailable ammunition stays --- rather than becoming a claimed zero. Drawing widgets additionally support custom lines, shapes and polygons.

Capture now spreads work across game frames and also reads deformable skinned wings. Weapons, drop tanks and cockpit helper geometry are excluded separately. An incomplete or unreadable result never replaces a usable previous outline. Wait for capture status to complete. Atomic native mesh reads and final contour extraction can still cause work spikes. Manual outlines and mirroring remain available.

Since 0.4.1 the weapon registry is refreshed periodically after loading. Modular missiles use native module ownership and this aircraft's registry, including separate transform roots. Empty native hardpoints appear as empty stations; a detected payload replaces the overlapping empty hardpoint. One broken weapon entry does not suppress following stations.

Capture airframe also follows native ProcWing2 graphics outside the Part tree. If baked wing meshes are unreadable, available native leading/trailing corners provide a simplified wing footprint. Unknown unreadable geometry or substantial disconnected contour pieces still report an incomplete capture and preserve the previous outline. After updating, run Capture airframe again, check the completion status and save the layout. Span, length and outline center are saved together. Actual Skipper detection and contour remain subject to in-game verification.
