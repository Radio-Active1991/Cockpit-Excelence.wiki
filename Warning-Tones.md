# Warning tones & speakers

Audio / warnings contains global stall warning and tone routes. The aural feature and individual routes default off. Sources include data value, Caution, Warning, STALL, RWR search event, RWR track and missile approach. Patterns include continuous tone, repeating pulse, alternating pitches, sweep and a short detection blip. An RWR blip can retrigger for a new search emitter while an earlier emitter remains present.

Name two different custom axes: volume and pitch. Create volume / pitch axes can add them in the hangar. Connect them to the corresponding stock speaker inputs. Pitch multiplies the speaker clip frequency: 1 equals100 Hz only for a100 Hz source clip. Set Base clip frequency to match the clip. Desired frequency divided by base frequency produces requested pitch; actual sound also depends on native speaker/audio limits.

Configure gain, priority, pitches, period and duration. Routes sharing one speaker mix by active priority. Separate speakers cannot share a pitch axis; volume/pitch roles cannot overwrite one another across routes. Disabling or deleting a route clears its previously owned outputs. Standard flight axes are not automatically claimed for audio. Other axis sources or speaker key inputs can affect the result. Test in game; offline checks do not establish audible frequency.
