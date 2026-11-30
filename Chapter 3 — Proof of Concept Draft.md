Welcome to Chapter 3!

---

_Disclaimer: This is a work of fiction. It is an unofficial, fan-created alternate-universe story set in the Mass Effect setting. All characters, companies, and events are invented or used fictionally, and none of it is affiliated with or endorsed by the rights holders of that franchise._

---

The table was supposed to move ten millimeters. It moved nine point six.

I stood at the gantry station in the loft with the laser profiler clamped to the bench and watched the number settle on my slate. I sent the table back to zero and commanded the move again. Nine point six one. Back, forward. Nine point five eight. The controller sent the same clean instruction every time, and the table disagreed with it by four tenths of a millimeter, a little differently on each pass.

"That's not noise," I said.

Dolores's voice floated up through the open hatch. "What isn't?"

"The table. It's undershooting."

"Is that bad?"

"It's bad if I want to find anything smaller than a coin."

She didn't answer, which meant she was busy with a customer. I could hear the murmur of the bay below, the whine of a lift, the soft chime of the payment terminal. The loft was quieter. The racks hummed along the north wall, the green status lights steady, and the gantry stood in the middle of the lab zone like a skeleton nobody had finished dressing.

I had built that frame over the past two weeks from heavy composite plate and aluminum extrusion, with twin linear rails along its sides, a cross-beam between them, and a table on a lead screw driven by a stepper motor. The robotic arm I'd bought from the liquidator was bolted to the other side of the room and wasn't part of this. The gantry was the foundation. Everything the scanner would do later would ride on whatever honesty this table had.

The controller had a correction table, a list of position offsets I could enter so the motor would deliberately overshoot at specific points. It was a legitimate feature, and in an hour I could have mapped the travel and typed in numbers until the readout said ten.

I didn't open it. A correction table is a lie told in the controller's favor. It makes the measurements agree at the places you check and says nothing about the places you don't. If the table was binding somewhere, no list of offsets would predict where.

I moved the profiler from the table to the rails and swept it along each one, logging a height profile at every millimeter. The right rail came back flat. The left rail did not. Across the middle third of its length it rose about a tenth of a millimeter, then settled again, a shallow hump you could never have seen without the instrument.

Then I checked the two rails against each other, laying the profiler across the cross-beam's reference stations at five points along the travel. At the near end the rails agreed. At the middle, the left rail stood a tenth of a millimeter higher than the right.

So the rails weren't in the same plane. The table's carriage spanned both of them, and as it traveled over the hump it was twisted slightly and then released. The lead screw was driving a table that was fighting its own guides, and the motor was losing position under load every time it had to push through the twist.

I could have stopped there, but I wanted the cause of the hump, not just its location.

I loosened the left rail and lifted it off. The mounting surface underneath was a milled aluminum strip, and when I laid the profiler along it I found what I had done to it. The strip was bowed. I had cut it in a single heavy pass the week before, and the cut had heated the metal and released stress in it. When it cooled, it had curved upward in the middle by about a tenth of a millimeter, and I had bolted a rail to that curve and called it flat. The rail was stiff enough to follow the bow almost exactly, which was why the two measurements agreed.

"I did this," I said to the room. "I rushed the cut."

The honest repair was to fix the surface. I carried the strip down to the shop, clamped it to the bench mill, and took four light passes at the crown, each removing a few hundredths of a millimeter, letting the strip rest between cuts so the heat could leave. I measured after each. The bow came down by stages, from a tenth to six hundredths to three to one. By the fourth pass it had flattened to a couple of microns across the whole length. I wiped it with a lint-free wiper and carried it back up.

Dolores was waiting at the bottom of the ladder when I came down for the second time. She wore her usual shop tunic, charcoal carbon-weave with the sleeves pushed up, and she held a mug in both hands.

"You've been up and down that thing six times in an hour," she said.

"Seven."

"Your mother used to do exactly that with a cylinder head. Up the stairs, down the stairs, grumbling." She looked at the strip in my hand. "What is that?"

"A rail mount. I cooked it when I cut it. It's bent."

"By how much?"

"A tenth of a millimeter."

She considered that. "That's a hair."

"A hair is enough to make the table fight its own rails. When it fights, it loses steps."

"Huh." She took a sip. "So you were wrong, and you're going back up to be wrong less."

"Yes."

"Good. That's the only job there is." She stepped aside to let me through.

I rebolted the strip and the rail, torquing the fasteners in a cross pattern. Then I checked the rail against the profiler again. Flat now, and coplanar with its partner within a few microns at every station.

The frame itself still needed attention. When I put the profiler on the floor plate, I found a shallow low spot under the rear left foot, about thirty microns. The loft floor wasn't perfectly flat, and my shim stack had followed it badly. I had a set of precision shims in graded thicknesses, thin stainless leaves stamped with their values, and I used them with patience and no trust in my first guess. I loosened each foot, measured, calculated what each needed, placed the leaves, tightened, and measured again.

The first pass left a residual twist of eleven microns across the frame's diagonal. The second left seven. The third and fourth did little. On the fifth, I found that one of my shims had a burr on its edge, and swapping it dropped the residual under two microns, below what the profiler could separate from its own noise.

I ran the table through its full travel, commanding ten-millimeter steps with the profiler tracking each one. Ten point zero one. Ten point zero zero. Nine point nine nine. Ten point zero zero. I ran it thirty times, then thirty more from different starting positions, because the first run had only covered the middle of the travel.

At the extremes, the error crept up to six hundredths of a millimeter. That was the screw's own tolerance, the best it could do. It wasn't perfect, but it was small and consistent, and I could build on small and consistent. A wandering error was something else entirely.

I logged it on the slate: _Rail mount stress-bowed (~0.1 mm) from heavy cut; re-surfaced. Rail coplanarity corrected. Frame twist shimmed to under 2 µm. Correction table NOT used. Re-measure after any move of the frame._

I stood back and looked at it. It was a frame with a table, rails, and a screw, and it now traveled where I told it to. That was all I wanted from it today.

On the bench beside it lay the long flat case that held the next stage of the work. I had been avoiding it for two days, because opening it meant admitting the foundation was finished.

I opened it.

---

The first screw went in crooked, and I knew it the moment I tightened it.

The transducer array had arrived as a single carrier plate with sixty-four small elements mounted in a precise row. It had to be fixed to the carriage with four screws. I had run the first one down before checking the plate against the reference edge, and the plate had rotated a fraction of a degree under the torque.

I backed the screw out, laid the plate flat against the carriage's reference face, and started over.

"One," I said, "is the number you check before you commit."

The layout had a plain logic. The carriage rode on the gantry's cross-beam and carried everything that would touch the phantom. At its center was the array, sixty-four elements in a line, facing down. That was the ultrasound half of the system. It sent sound into a target and listened for what returned, and the delay of each echo told me how deep the reflection was. Sound could see beneath a surface but not what the surface looked like.

On either side sat an optical housing, a sealed block with a small camera and a ring of low-power illuminators. Light could see the edge of a wound, the color of the skin, the texture, and nothing beneath it. Each half covered the other's blind spot, and the scanner's whole value would come from fusing the two.

Behind them, on a short arm bolted to the same carriage, sat the bench-scale gel closure head.

It was the component I had been most careful about, because it was the one that did something to the world. A small cartridge of bio-gel fed a fine nozzle through a thin tube, driven by a micro-pump. The head laid a bead of gel along a line I specified. That was all it did. It had no judgment and no discretion, and I had written the label on its mounting bracket myself: _APPLICATOR. EXPERIMENTAL. BENCH USE ONLY._

I reseated the array plate, checked its alignment with the profiler before tightening anything, and checked again afterward. The sixty-four elements sat in a straight line within tolerance.

Cabling came next, and cabling was where integration always began to show its seams.

Each element had its own signal line, bundled in pairs into a flat ribbon that ran from the array to the acquisition board on the gantry frame. The ribbon had to travel with the carriage, flexing through a drag chain as the carriage moved along the cross-beam. I laid it in the chain, cut it to length, and pulled it snug. I had measured the length three times and cut it once.

At full travel it was five millimeters short.

The ribbon pulled taut at the connector and tugged on the array. I had accounted for the straight run and forgotten the arc of the chain.

"Of course," I said, and cut a longer one.

I seated the new ribbon, ran the carriage through its full travel by hand, and watched the path. It rolled in a clean curve with a few centimeters to spare. I added a strain relief at the array end, a small clamp bolted to the carriage, so the connector would never carry any weight.

The optical housings came next. Each one hung at the end of a short bracket, level with the array's face and four centimeters to one side. That worked with the array alone. Then I attached the gel head's arm, ran the Y axis to its limit, and watched the delivery tube swing into the left housing and rub against its casing.

I stopped the carriage. The tube had a minimum bend radius, and the arm's swing took it past that radius against the housing. A long scan would have kinked it and starved the nozzle.

I had three options. I could shorten the arm's swing, which would cut the head's reach. I could move the housing, which would change its view angle and cost a day of recalibration. Or I could reroute the tube.

I rerouted the tube. A small printed guide held it against the arm and let it exit toward the rear, away from the housing. I shortened the free length so it couldn't swing wide. At full Y travel the tube now cleared the housing by seven millimeters. I ran the carriage to its limit five times, measuring the clearance each time.

The right side had a smaller version of the same problem, a cable strap that brushed the housing at one corner. I swapped it for a shorter strap and moved on.

The loft was dim by the time the main assembly was bolted together. Dolores had gone home hours earlier with a tired wave from the hatch, and the bay lights below had cycled off on their timers. Only the bench lamp and the green lights on the racks lit the lab zone.

I started the dry checks. First, with everything powered off, I moved the carriage by hand through its whole travel, watching the cables and tube and listening for any rub. Nothing caught. Then I powered the controller alone, motors disabled, and confirmed each sensor reported a sane value. Then I brought up the array at the lowest drive level the system allowed, with no phantom in place.

Sixty-three channels came up. Channel forty-one returned nothing.

I counted them on the display one by one, because I wanted to see every channel and not trust a summary line. Then I reseated the ribbon at the array end and watched forty-one light.

"That's integration," I said. "Parts that work alone, and a connector that hasn't quite seated."

I made a short list of what remained. The carriage felt slightly loose when I pushed it by hand, a looseness I would have to measure. The array's baseline looked noisier than I liked. And nothing had been pointed at a real target.

I switched off the array and stood looking at the machine. Sound and light, a gel head behind them, a frame beneath. It looked small and a little awkward, a thing built from salvaged parts and spent evenings.

But it was one machine now, not a bench of components, and in the morning I could start finding out everything that was wrong with it.

---

There was a bright line at thirty-one millimeters that had no business being there.

I stared at it on the display. The phantom in the tank was a block of uniform gel with a single thin wire strung through it at eighteen millimeters, and the array should have shown exactly one reflection, the wire. It did. The wire was crisp and well placed. But below it, at thirty-one, a second line glowed, fainter but unmistakable, running across the full width of the image like a shelf.

I had cast the phantom myself. The gel was uniform from the wire to the floor of the tank, which sat fifty-two millimeters down. There was nothing at thirty-one.

I ran the scan again. The ghost came back. I moved the carriage to a different position and ran it a third time, and it came back in the same place, a little different in brightness.

My first suspicion was the carriage. It had bothered me since the assembly, because it had a faint clunk when it changed direction. I measured it directly, commanding the carriage forward five millimeters and back five millimeters and comparing where it stopped. It didn't return to the same spot. It stopped about eighteen hundredths of a millimeter short.

Backlash. The lead screw and its nut had a small gap between them, and when the carriage reversed, the screw had to turn a little before it caught the nut and began to push. Every reversal lost that much. Any image built from scans taken in both directions would blur by the same amount.

I wrote it down as problem one and made myself keep it separate. A ghost at a fixed depth was a different kind of thing from a variable position error. They didn't smell like the same problem, and I didn't want to confuse them just because they had appeared on the same morning.

I fixed the backlash first, because I understood it. The nut was a plain flanged nut. I replaced it with a preloaded pair, two half-nuts pressed against opposite faces of the thread by a small spring, so there was never a gap to cross. I tensioned the spring until the carriage moved smoothly without binding, then ran the reversal test thirty times.

It returned to within about two hundredths of a millimeter each time.

"That's the carriage," I said.

I went back to the display, and the ghost was still there.

That told me something. If the carriage had caused it, the ghost should have shifted or sharpened with the repair. It sat exactly where it had been, at thirty-one, as bright as before. It wasn't mechanical.

I thought about what could put a line at a fixed depth. Sound travels at a known speed, so a fixed depth means a fixed delay after the pulse. Something was arriving the same number of microseconds after every transmit, regardless of what the water and gel were doing. A reflection from a wall would do that, but nothing in the setup was thirty-one millimeters from the array.

So I tested the cleanest case. I lifted the array out of the water and held it in the air, with nothing in front of it, and scanned.

The ghost was still there. No tank, no gel, no water, nothing for sound to bounce from, and the line sat at thirty-one, unchanged.

That settled it. The ghost was electrical, a signal appearing in the array's output even when no echo existed.

I handed the problem to the processing blade. I fed it the raw channel data from the scan in air and asked it to compare each channel against its neighbors.

_Artifact present on all 64 channels. Amplitude highest on channels 30 to 42. Timing locked to motor driver switching cycle. Correlation with driver output: 0.91. Cause not determined._

It was a tight pointer, but a correlation was not a cause, and I had been wrong enough that week not to trust a number just because it was precise. I checked it by hand. I disabled the gantry's motor drivers entirely, so no current flowed in any motor, and scanned in air.

The ghost vanished. The baseline went flat.

I re-enabled the drivers and it returned. I enabled one at a time. The Y-axis driver alone produced it at full strength. The X-axis driver produced a weaker version.

Now the picture was clear. The drivers switched large currents at high frequency, and the switching threw off electromagnetic noise. The signal ribbon ran in the drag chain beside the motor cables for most of its length. The pairs were picking up the noise across that small gap, and the acquisition board was reading it as an echo at a fixed delay.

I applied two fixes, because there were two faults.

The first was grounding. Each signal pair had a drain wire meant to tie its shield to ground, and I had grounded them at both ends, at the array and at the board. That formed a loop, and a loop is an antenna. I re-terminated every drain at the board end only, so each shield met ground at a single point.

The second was shielding. I cut a length of braided alloy sleeving, a flexible woven tube of fine conductive wire, and slid it over the whole ribbon where it ran beside the motor cables. I grounded the braid at the board, once, and separated the motor cables into their own bundle on the opposite side of the chain.

It took two hours to do properly. When I finished, the chain held two clean runs: the signal ribbon in its silver braid on one side, the motor cables bundled on the other.

I powered up and scanned in air. Flat baseline. I looked for the ghost and couldn't find it. I put the array back in the tank and scanned the phantom: one bright line at eighteen millimeters, a little ordinary grain at the floor of the image, and nothing at thirty-one.

I should have been satisfied. I wasn't, because the Y-axis driver had been the worst offender, and so far I had only tested with the motors energized and standing still. I commanded a slow continuous scan across the phantom and watched the image build.

The ghost stayed gone, but a faint ripple appeared, a periodic texture that followed the carriage's motion. It was far weaker than the old artifact, but it was real, and it only appeared when the motors ran.

I wrote the summary and left the ending open: _Carriage backlash corrected with preloaded split nut; reversal error now about 0.02 mm. Ghost echo at 31 mm traced to motor driver noise coupling into the array signal pairs (persists in air, vanishes with drivers disabled). Corrected by single-point grounding of pair drains and braided alloy sleeving, motor cables separated. Ghost not visible in static or air scans. Residual ripple during continuous motion: unresolved._

The first improvement had worked. I knew better than to treat it as the last.

---

The safety relay tripped at the end of the Y-axis homing run, with a hard electrical click I could hear across the loft.

I stood at the control station with my hand still over the button. The machine had done what it did every morning. It started the Y axis moving toward its home position, looked for the home flag, stopped, and declared itself zeroed. This time, as it approached the end of travel, the carriage had stopped dead, the motor had gone slack, and a red indicator had lit on the relay panel.

The safety chain was a series of hardwired contacts I had built into the gantry's power path: end-of-travel limit switches, a door interlock on the lab partition, and a manual stop. If any contact opened, the relay dropped, and the relay cut power to the motor drivers. It didn't consult the software or wait for a command. If the chain broke, the motors died.

Something had broken it, and I needed to know what.

The shortcut sat right there on the panel, a small terminal block where I could put a jumper across the relay's input and make the chain think it was closed. It would take thirty seconds. The homing run would finish and the machine would zero, and I could go back to the interesting problem.

I looked at the terminal block and left it alone. The relay wasn't an obstacle. It was a report. A contact had opened, and until I knew which one and why, I had no idea whether the machine was safe. A jumper would hide the symptom and leave the cause waiting for a day when I wasn't standing next to it with my hand on the stop.

I reset the relay and opened the monitor view on my slate, where each contact in the chain had its own line. I ran the homing sequence again at reduced speed and watched.

The home flag triggered normally. The carriage began to decelerate. Then, a fraction of a second later, the Y-axis end-of-travel limit switch opened, and the relay dropped.

The order told me everything. The home flag and the limit switch sat only eleven millimeters apart. The routine was supposed to approach the flag slowly, stop on it, and back off. But the approach speed was too high. The carriage reached the flag, began to slow, and coasted past before it could stop, far enough to hit the limit switch.

The switch had done its job and so had the relay. The mistake was mine. I had set the homing speed during the gantry's first power-up, when the frame was empty and I wanted it to move briskly. The carriage now carried the array, two housings, and the gel head, and it took longer to stop. A speed that was safe empty was too fast loaded.

"I keep doing this," I said. "Setting numbers for the machine I had instead of the one I built."

I made two changes. First, I rewrote the homing routine as a two-stage approach. A quick move brought the carriage to within a few centimeters of the flag, then a slow creep covered the last stretch, slow enough to stop in under a millimeter. Second, I loosened the flag's bracket and shifted it another six millimeters back from the limit switch, widening the gap to seventeen. It wasn't strictly necessary once the speed was right, but I wanted margin. The limit switch was supposed to be the last line of defense, and I didn't want to lean on it every morning.

I touched nothing in the relay or the chain.

The new sequence moved quickly, slowed, crept up on the flag, and stopped with a faint tick. The relay stayed closed. I ran it twenty times from different starting positions. Then I opened the lab door deliberately in the middle of a run to confirm the interlock still dropped the relay. It did, instantly and completely. I closed the door, reset, and ran ten more.

Thirty of thirty, no trips.

"Fixed," I said, "not hidden."

The processing blade logged the result in its usual flat style: _Homing sequence: 30 of 30 completed without safety relay trip. Interlock test: relay dropped on door open as expected._ I wanted nothing else from it.

Dolores's head appeared at the hatch. "Was that you? The click?"

"Safety relay. It's fine. It did what it was built to do."

"Did you do something stupid?"

"I set a speed that was too high."

"Then it was stupid and the machine was smart." She climbed the last rungs and came to stand beside me, watching the carriage settle at home. "Does it always scare you like that?"

"I'd be worried if it didn't."

She nodded as if that were the right answer to something she hadn't asked, then looked at the slate in my hand. "What's the other one? The wavy one you were muttering about last night?"

"A ripple in the image when the carriage scans continuously."

"Is it the same ghost?"

"No. It's weaker. And I think it's the motor again."

"So you fixed the loud version and now there's a quiet version."

"Yes."

"That's how it goes with radios, too," she said. "My father used to say you only hear the hum once you've killed the buzz."

I set the carriage to scan slowly across the phantom, acquiring as it moved, and let the image build. The ripple came up as faint bands across the picture, evenly spaced, and when I slowed the scan the bands widened, and when I sped it up they tightened. They were locked to the stepper's step frequency.

The braid had stripped most of the noise, but a continuously stepping motor is a steady source, and even a small residue was enough to etch a pattern.

I could have tried to shield harder, with another layer of sleeving or ferrite cores on every cable. But the ghost echo had taught me two things. The first was that when a noise source is steady, the better solution is to stop listening while it speaks. The second was that stopping the carriage wouldn't be enough. The ghost had shown up with the motors standing perfectly still, because an energized driver holding a position is still switching current. If I wanted a quiet array, the drivers had to be off, not merely idle.

I rewrote the scan routine. The carriage would move to a position and stop. It would wait for the motion to settle. Then the controller would release the motor outputs through its own enable line, leaving the safety chain exactly as it was, and acquire the echo data while the drivers were silent. Only after the acquisition would it re-enable the drivers and move on. Movement and listening would never overlap.

That only worked if the carriage stayed where I had put it. The axis ran horizontal, so gravity had no component along the screw, and the preloaded nut gave the thread some friction. I didn't trust either of those facts until I had measured them.

I put the profiler on the carriage, moved to a station, let it settle, and released the drivers. The carriage jumped about fifteen microns. The rotor, freed of its holding current, had slipped into the nearest detent. Fifteen microns wasn't much, but I didn't want an unmeasured shift in the middle of every acquisition.

I mapped the positions where the unpowered rotor settled naturally, then changed the final approach so the carriage always landed on one of those positions. Then I tried again. With the drivers released, the profiler showed no change I could separate from its own noise. I left them released for the full acquisition interval, about four seconds, and watched. Nothing moved. I leaned on the bench and tapped the frame with the heel of my hand while the carriage sat unpowered, and it didn't creep.

Then I tested repeatability instead of assuming it. I ran thirty complete cycles of move, settle, release, acquire, re-enable, returning to the same station each time. The carriage came back to within about a hundredth of a millimeter.

It was slower. A scan that had taken forty seconds now took nearly three minutes. But speed wasn't what I needed. I needed clean data. There was no production schedule and no one waiting on the machine, and I could trade time for certainty.

I ran the same phantom with the revised routine and looked at the image.

The bands were gone. The wire sat in the display as a single sharp line with nothing around it but the faint, ordinary grain of the gel. I overlaid ten scans, and they agreed to within a few hundredths of a millimeter.

"Better," Dolores said, squinting at the display. "I don't know what I'm looking at, but it's calmer."

"That's exactly what it is."

I wrote it into the log: _Y-axis homing fault: approach speed too high for loaded carriage, overrun into limit switch. Corrected by two-stage approach and relocation of home flag; safety relay and chain unchanged and verified. Motor crosstalk during continuous scanning eliminated by changing to a move, settle, release drivers, acquire, re-enable routine. Final approach on mapped unpowered rest positions to avoid detent shift (15 µm observed on first release). Carriage holds position unpowered; return repeatability about 0.01 mm over 30 cycles. Slower, cleaner. Not optimized._

I looked at the last two words. They were true, and they were fine. The machine could now home safely, move repeatably, and acquire clean data. It was ready to face something I hadn't rigged.

I looked at Dolores. She was reading the log over my shoulder, lips moving slightly.

"You said you wanted a real test," I said.

"I did." She straightened. "Tomorrow. I'll bring the things."

---

"Turn around, Kenji."

I faced the loft's north wall with my hands clasped behind me and felt ridiculous. Behind me, Dolores was setting things down on the bench with careful little clicks.

"I'm not looking," I said.

"You're thinking about looking. I can hear it."

She had come up the ladder an hour earlier, carrying a shielded tote that technically broke the rule I'd written in my own access log. I'd noted the violation with a short laugh and checked the contents at the wired station out of habit. Nothing in it had a radio or a processor. A gel block from my stock. A silicone balloon from the box I'd bought for phantoms. A thin blade. And something small and pink that I hadn't recognized until she turned it over in her palm.

"An eraser?" I'd asked.

"From Linda's desk, in the back office. There's a drawer of her old school things. I found it last week." She had held it up, a plain block of rubber, worn at one corner. "You said you wanted a blind test. A real one. I'm not going to put in only what you've taught it to find."

"What do you want me to do?"

"Stand over there and don't look."

So I stood and listened. I heard the scrape of the blade, the soft squelch of gel, the slow clink of the tank lid. Once I heard her mutter, and I almost turned. She was deciding where things went, and she was taking her time.

"Done," she said finally. "Turn around."

The tank sat on the bench with its lid closed and the array already positioned above it. Somewhere inside, in an arrangement known to exactly one person in the room, was the phantom.

"What's in it?"

"A cut, a balloon, and something else." She folded her arms. "That's all you get."

"Can you at least tell me whether it's easy?"

"No."

I laughed and went to the control station.

I thought about what I was about to do. Everything I had tested the machine against, I had built and measured myself. A system that performs well on its builder's tests has learned its builder's habits, and only a stranger's test says anything about it. The honest question was whether it would behave sensibly when it met something I hadn't prepared it for.

"If it gets this wrong," I said, "I want you to tell me."

"I wasn't planning to be polite."

I loaded the standard sequence, the one that moved, settled, released the drivers, and acquired, and started the run.

The carriage homed, creeping onto its flag and stopping with its small tick. It traveled to the first position, paused, pinged, and moved on. Dolores stood at my shoulder, watching the display. The image built slowly, strip by strip.

"What am I looking at?"

"Two halves of one picture." I pointed at the left side, where a pale line ran across the gel's top face. "The camera sees the surface. The sound tells me what's underneath. Where both can see the same thing, they check each other. Below the surface, it's only sound."

The map resolved. The cut appeared as a dark notch in the surface, narrowing to a point beneath. The machine drew a bracket around it and attached a label: _Linear defect, surface-breaching, depth 7 mm, length 24 mm. Optical and acoustic agree. Confidence: high._

"It found the cut," Dolores said.

"It found something shaped like a cut. We don't know that it's right yet."

"Then I'll say when."

A second structure came up lower and to the right, round and smooth-walled, slightly darker than the gel around it. The label followed: _Fluid-filled cavity, wall consistent with silicone. Acoustic classification only; no optical view. Confidence: moderate to high._

"The balloon," I said.

"Is that right?"

"You tell me."

She watched the outline for a long moment. "Keep going."

The scan moved on. At the far edge of the phantom, buried deep in the gel, the display built a third object, small, dense, sharply outlined in the sound image. The machine bracketed it and began to write a label. Then it stopped, deleted the draft, and displayed something else.

_Object detected at depth 19 mm. No optical view. Acoustic signature outside catalogue. Classification: UNKNOWN. Confidence: insufficient._

Something in my chest loosened that I hadn't known was tight.

"Unknown," I said.

Dolores leaned closer. "It doesn't know what it is?"

"No. It's saying it can't tell."

"I thought it used the camera too."

"Only for what the camera can see. You buried that, so all it has is the sound."

"I buried it on purpose," she said. "I wanted to see what it did with half its eyes shut."

"And it told us it had half its eyes shut."

"It just gives up?"

"That's the right answer. If something isn't in what it's been taught, it should say so and not guess."

"And if it had guessed?"

"I'd have had to start over."

She straightened, crossed to the tank, and lifted the lid. She reached into the gel at the edge and drew out the pink block, still faintly dripping, and held it up between two fingers. "Linda's eraser."

"It couldn't classify it."

"No. And if it had called it bone, or a tumor, or a piece of metal, I'd have told you to take the whole thing apart." She turned the eraser over. "I put it there because I wanted to see whether it would lie."

"It didn't."

"No." She set the eraser on the bench beside the tank. "Good."

I looked at the display, where the word still sat, small and plain. I had written the logic that produced it, and I had tested that logic on synthetic data and on blocks I'd cast myself. This was the first time it had met something it truly didn't know, and it had said so. It was a small thing, and it was the thing I cared about most.

"The cut," Dolores said. "Now what?"

The prompt at the bottom of the display had changed. The machine had located and measured the wound, and the gel head was ready, but before it would move, two lines appeared in plain text.

_Clinical closure requires examination and attestation by a qualified clinician. No clinical attestation received._

_Bench protocol available: phantom experiments only._

"That's the gate," I said.

"What gate?"

"The machine won't close a wound on its own. A clinician has to examine it and attest that closing is appropriate. That requirement doesn't change. The second line is the bench entry. It lets whoever's running an experiment authorize a closure on a phantom. It's logged as a different kind of record, and it doesn't count as a clinical attestation."

She frowned. "Who's the clinician?"

I should have expected the question sooner than I did. "No one. Not yet. A real clinician would have to sign before anything touched a patient. Right now there's no patient and no clinician. There's a block of gel and an experiment."

"And you're not a clinician."

"No."

"Neither am I." She said it flatly, without accusation. "So what am I signing?"

"That you've looked at the phantom's cut and you agree the experiment should go ahead. That's all. It's an authorization for this test, and it has no clinical weight. It can't stand in for a clinician, and it doesn't loosen the requirement for one."

She studied me. "I'm not going to tap a button because a screen asks me to."

"I'd want you not to."

She leaned over the tank. She looked at the cut under the bench light, turning her head to see the depth, and touched a gloved finger lightly beside it. She took longer over it than I would have. When she straightened, she said, "It's clean. Nothing caught in it. No bits in the edges. For the experiment, I'd run it."

"Then enter it."

She tapped the bench-protocol field, read the confirmation text aloud, and pressed the button. A new line appeared: _Bench-protocol authorization logged. Phantom experiment only. Not a clinical attestation. Not valid for treatment of any patient._

The first line stayed where it was: _No clinical attestation received._

"It's still asking for the real one," Dolores said.

"It should be."

"Go ahead, then," she said.

I started the closure. The carriage moved to the cut and stopped. The gel head lowered, and a thin bead of clear bio-gel flowed along the wound. The head traced it from one end to the other at a steady pace and lifted away.

For several seconds nothing seemed to change. Then the gel began to set. Its surface turned from glossy to matte, and the edges of the cut drew together beneath it. In the optical view, the notch narrowed to a pale seam.

"It's sealed," Dolores said.

"It looks sealed." I ran a second scan along the line and asked the ultrasound to look beneath the bead. The depth map showed the gel filling the wound from the bottom up, with no void along the seam. "Full depth."

She pressed the edge of the seam very gently with her gloved fingertip. It held. She pressed a little harder. It held.

"Well," she said. "It works."

"On a block of gel."

"On a block of gel." She looked up at me. "Don't write that you healed anything. You sealed a cut in a lump of gel in a loft, with the shop manager signing off on the experiment."

I wanted to say she was more than that, then realized she was making a point, and she was right. I opened the log and changed the entry I had been about to write. Where I had typed _wound closed successfully_, I put: _Bench phantom closure applied; seam intact on probe and re-scan. Experiment authorized by non-clinician under bench protocol; no clinical attestation given or implied. Result applies to gel phantom only._

"Better," she said, reading it over my shoulder.

I saved the log and sat back. The loft was quiet except for the fans. The tank sat on the bench with its lid off, the cut now a pale line, the balloon a smooth shadow, the eraser lying beside it where Dolores had put it down.

The scanner had found a wound and a balloon, declined to name a thing it didn't know, and sealed a seam only after a human had looked and authorized the run. It had done all of that in controlled conditions, on a phantom, under a bench authorization that carried no clinical weight, with a machine I had been tuning for weeks. It proved the approach could work. It didn't prove the machine was safe or reliable, and it said nothing about a real patient, a real clinician, or a real hospital.

Those things would need systematic validation, proper clinical evaluation, and safety engineering that didn't exist yet. They would need people who understood things I didn't. And they would need protection, because what I had built in this loft was now worth taking.

"You're thinking," Dolores said.

"Yes."

"About what comes next."

"About what has to."

She picked up the eraser and turned it over, looking at the worn corner. "Linda used to say a repair isn't done until it's been through a winter."

"This hasn't been through a winter."

"No." She slipped the eraser into her pocket. "But it got through today. That counts for something."

I looked at the gantry, the racks, and the open tank. Then I shut the array down and powered off the controller, one switch at a time, and the loft grew quiet around us.

---

### Author's Notes

This chapter is where the story stops talking about the idea and starts building it. I wanted Kenji to go from a promising pile of components to a working proof of concept, and I wanted every step to feel earned: a rail mount bent by his own rushed cut, a connector that doesn't quite seat, a ghost in the signal that turns out to be the machine's own motors. None of these problems are dramatic on their own, but together they separate a drawing from a device, and showing them one at a time felt more convincing than any single breakthrough.

I gave the blind test to Dolores because it only means something if Kenji can't control it. She chooses the contents, she buries Linda's eraser where the camera can't see it, she insists on actually looking at the wound before she authorizes anything, and she's the one who reminds him that a sealed seam in a block of gel isn't a healed patient. I wanted the scanner's best moment to be a refusal, a machine saying "unknown," because that is the behavior I most want readers to trust about this technology. I also wanted Kenji to be wrong in small, human ways, like setting a homing speed for an empty frame, and to respond by fixing the cause instead of hiding it.

A successful demonstration is a milestone, not a finish line. The prototype works in controlled conditions under a bench authorization that carries no clinical weight, and everything that would make it a safe, validated medical product is still ahead of it. Kenji knows that by the end, and so does Dolores, and I think that shared understanding is the real result of the chapter.

Thank you for spending time and effort on my work. If you're interested in reading more of the finalized versions, you can visit my Patreon. The link is in my signature.