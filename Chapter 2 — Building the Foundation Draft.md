Welcome to Chapter 2!

---

_Disclaimer: This is a work of fiction. It is an unofficial, fan-created alternate-universe story set in the Mass Effect setting. All characters, companies, and events are invented or used fictionally, and none of it is affiliated with or endorsed by the rights holders of that franchise._

---

The scheduler had marked the calibration job as ready, and the calibration job was not ready.

I sat at the loft bench with the dependency view open on the left display and the raw job definition on the right. The task manager's summary line was cheerful in the way only a status flag can be: _Job 14, importer array calibration: all prerequisites satisfied. Queue position: next._ It had been telling me that since the previous evening, and I had trusted it for exactly as long as it took to read the file the job was going to consume.

The file was the scanner importer array's geometry definition. It described where each element of the early test array sat relative to the others, and the calibration job used those positions to work out timing offsets. If the positions were wrong, every offset downstream would be wrong in a way that looked perfectly reasonable.

The first number I opened was the element pitch. _3._ No unit.

I opened the second file, the one the importer wrote when it read the array's hardware descriptor. _Pitch: 3, unit: mm._ That one was right. Then I opened the one the scheduler used to build its prerequisite checks. _Pitch: 3._ Again no unit, and a comment beside it in my own handwriting-turned-text: _cm, per bench measurement._ I had typed that note weeks ago from a rough early reading and never checked it. The prerequisite file was the only place the scheduler looked when it decided whether the geometry was ready. It never opened the hardware descriptor at all.

I leaned back on the stool.

Three centimeters and three millimeters. A factor of ten. The geometry file's bare 3 would be read by the calibration job as centimeters, because the job treated any bare length that way, and the real array was three millimeters. The scheduler had compared the geometry file's 3 against the prerequisite file's 3, found them equal, and declared the dependency satisfied. It was right in the narrow sense that 3 equals 3. It had no idea they meant different things, because I had never told it that units were part of the data.

I wasn't angry at the scheduler. It was doing exactly what its locked core told it to do. The fault was in what I had fed it, and in the shortcut I had taken three weeks ago when I wrote the first dependency framework quickly and promised myself I would tighten it later.

"Later" had arrived.

I pulled the job from the queue first, so nothing could run against bad data while I worked. Then I did what I should have done at the start and checked how far the problem reached. I searched every file on the experience store for bare numeric values attached to physical quantities. The search returned forty-one hits. Most were harmless: counts, indices, ratios. Seven were lengths, two were frequencies, and one was a temperature I had entered in Celsius in one file and, I discovered with a small cold feeling, Kelvin in another.

I wrote the fix in three parts. First, I changed the data format so that every physical quantity carried its unit as part of the value. A pitch was no longer _3_; it was _3 mm_, a single object that could not be separated from what it meant. Second, I added a conversion layer that normalized everything to one internal unit on the way in. Third, and most importantly, I told the scheduler to refuse any value that arrived without a unit. If a file didn't say what it measured, the job did not run, and the failure message named the file and the line.

I compiled the changes on the scheduler's development partition, not its locked core. The core only decided how it behaved; the data format it read was mine to change. It took the rest of the morning to convert the forty-one values and to correct the one genuine error, the prerequisite file's pitch, which my note had recorded as 3 cm in place of the measured 3 mm. The geometry file's bare 3 became 3 mm once it carried its unit. I confirmed the real value the slow way, with the laser profiler across the physical array on the bench. Three millimeters, plus or minus a few hundredths.

Then I ran the regression set, the group of old jobs whose answers I already knew. I had saved eleven of them. Ten passed identically. The eleventh returned a slightly different timing offset than before, and for a moment I felt the particular dread of a fix that breaks something.

I stopped and read the difference. It was in the fourth decimal place. The old result had been computed with the wrong pitch and happened to land near the right answer by coincidence, because the job's tolerance was loose. The new result was correct. I checked it against a hand calculation, entered the new value as the reference, and re-ran the set.

Eleven of eleven.

Last, I tried to break it. I fed the scheduler a geometry file with the unit deleted. It refused, and the message was exactly as specific as I had asked: _Job 14 rejected. File: array_geometry, line 6. Quantity 'pitch' has no unit._ I fed it a file with the unit misspelled. Rejected again. I fed it a value in inches, which no sane person would use here, and it converted it correctly.

I put the calibration job back in the queue and watched it run to completion. The offsets it produced matched the laser profiler's measurements to within the tolerance I had set.

It was a small thing. No one outside the loft would ever know it had happened. But I wrote a line in the session log anyway, because it mattered more than any of the fancy work: _Specialist output is only as good as its inputs. Check the inputs. Always the inputs._

Downstairs, the shop's door chime sounded and I heard Dolores's voice, level and unhurried, greeting someone. I saved my work, locked the terminal, and went to see what the day had brought.

---

The van arrived on the back of its own recovery drone, which was never a good sign.

"It cut out on the third stop," said the driver, climbing down from the cab with a slate in his hand. He wore a pale blue Pacific Linen tunic with the company's wave mark at the collar. "Power just dropped. I lost the lift gate, the climate, everything except the lights. It came back after twenty minutes. Dispatch told me to bring it here before I tried it again."

"Smart of them," I said.

I signed the receipt on his slate and got the van onto the lift. It was a medium delivery vehicle with a solid-state drive pack under the floor, a boxy white composite body, and about two hundred thousand kilometers on it. The kind of van that earned its keep every day and was only noticed when it stopped.

I plugged the wireless scan-block into the diagnostic port and let it handshake with the vehicle's controller. The legacy slate showed the fault history almost immediately. Three derate events in the last nine days, each triggered by the same code: _Pack thermal management, coolant flow below threshold._ Each time, the controller had cut drive power to protect the pack, exactly as it was designed to.

So the pack wasn't failing. Something was keeping it from staying cool.

"Does it happen more in warm weather?" I asked.

The driver considered. "More on long routes. When I've been on the highway a while."

That fit. A coolant problem would show up under sustained load. I lowered the van's belly shield and ran the inductive trace wand along the coolant loop. The pump sat near the front of the pack, a small sealed unit with a controller bolted to its side. The wand showed the pump drawing the right current at idle. I loaded the circuit through the scan-block, forcing it to run at the flow rate the pack would demand on the highway, and the current ripple on the slate began to wander.

"Pump's dropping out," I said. "Not all the way. It's stalling and recovering. Under load, it stalls long enough that the pack overheats."

"Can you fix it?"

"Replace the pump, probably the controller too. They come as a unit." I checked the parts list on the logistics slate. "I've got one in stock. Give me two hours."

He went to wait in the front office, and I got to work.

I enjoyed it more than I'd expected to. It was clean, honest work with a clear question and a physical answer. I drained the loop into the recovery reservoir, unclipped the old pump, and noticed the real cause as I lifted it free: the impeller shaft had a faint scoring line, and the coolant that came out with it carried a faint grey haze of fine particles. A cheaper filter upstream had let debris through, and the debris had worn the pump.

That was the thing I would have missed if I'd only swapped the part. A new pump on a dirty loop would have lasted a few weeks. I flushed the entire circuit twice, replaced the upstream filter with a better one from the rack, and tested the fresh coolant by running it through a particle counter before I refilled the loop.

When I powered the van up and forced a sustained highway-rate flow through the new pump, the current stayed flat. I held it there for twenty minutes while the pack temperature dropped and stabilized. The fault history cleared and stayed clear.

I wrote the three lines on the work order. _Pump stalled under load; impeller scored by debris. Replaced pump and upstream filter, flushed loop. Recheck filter condition at next fleet service._

While the final test ran, I went to the parts rack with the e-ink logistics slate and started the other job I had been postponing.

The shop's inventory was a mess, and not because anyone had been careless. Linda had kept it well, but she had kept it for an automotive shop. Now I was trying to track a second kind of inventory, the hardware I needed for the loft, and the two lists kept bleeding into each other. A connector I needed for the scanner was sitting in a bin of vehicle harness parts. A set of precision fasteners I'd bought for the gantry had ended up with the brake hardware.

I started at the left end of the rack and worked right, scanning each bin with the slate's reader and tagging it. Every item received a label that said which side of the business it belonged to: _shop_ or _lab_. Items that could serve both got a third tag, and for those I made a rule: shop stock came first, because the shop paid for everything else. If I borrowed a part from the shop for the lab, the slate logged it as a loan, and the loan had to be paid back or bought out.

Dolores appeared at my elbow while I was scanning the fourth shelf.

"You're doing it properly," she said.

"I'm trying."

"No. I mean you're doing it the way she did." She watched the slate for a moment. "She'd have hated seeing two businesses share a drawer."

"They were already sharing it. I'm separating them."

"Good." She looked at the lab-tagged bin on the left, the small growing pile of fasteners, cable stock, and spare modules. "How much have you taken out of shop stock so far?"

It was the right question, and I had the answer because I had already run it. "Forty-three items. I've bought out thirty-one and logged twelve as loans."

"And the loans?"

"Paid back by the end of the month, or bought out."

She nodded slowly. "That's the part people forget. Borrowing from yourself still counts as borrowing." She tapped the bin. "What's still missing?"

I opened the lab list. It was short, and every item on it was something I could not find in either side's stock: a second rack frame, more server capacity, a robotic arm, a ventilation duct for the loft, and a stack of shielded cable.

"Hardware," I said. "Mostly the big pieces."

"You're going to need a place that sells those."

"I know of one. A liquidator yard in the industrial district. They clear out decommissioned equipment from labs and fabrication floors."

"Used."

"Used."

She was quiet for a second, in the way she got when she was deciding whether to say something. "I told you I'd come when you were ready. Are you ready?"

I looked at the slate, at the list, at the shop around me. Behind me, the van's test cycle ended with a soft chime from the scan-block.

"I need one more day to finish a test in the loft," I said. "Then yes."

"Day after tomorrow, then. I'll move the morning appointments." She started to walk away and then paused. "You did the van well."

"It was a simple repair."

"It was a simple repair that you took the time to do right." She went back to the counter.

I finished the work order, returned the loop to its normal pressure, and called the driver back from the front office. He checked the fault history himself on his slate, saw it clean, and thanked me. When he drove the van out of the bay under its own power, I watched it go until it turned the corner.

Then I went back up the ladder.

---

The tank was a rectangular composite basin, sixty centimeters on its long side, that I had built from salvaged panels and sealed along every seam. It sat on a rigid bench in the corner of the loft, filled with degassed water that I'd let settle overnight. A small thermal probe hung in one corner, wired into the rack. The array hung from a positioning stage above, its face a few centimeters below the surface. It was the early test array, a small experimental unit I had put together to learn what the signal looked like. The properly built assembly was still ahead of me.

In the tank, at the center, was the phantom.

It wasn't much to look at. A frame of thin rods held a block of tissue-mimicking gel with three thin wires strung through it at known depths and spacings. The wires were the target. If the array could find them in the same place every time, the scanner had a future. If it couldn't, nothing I had written in the software mattered.

I ran the first scan and watched the image build on the display.

The wires appeared, three bright lines in a dark field. The depths looked right. The spacing looked right. I felt a quick pulse of satisfaction, then made myself repeat the scan.

The second image was nearly identical. The third wasn't.

I ran twenty scans, one after another, and overlaid them. They didn't line up. The middle wire wandered across the image by more than a millimeter from scan to scan, drifting sideways as though someone were tapping the phantom. The outer wires were steadier, but not by much.

I checked the obvious causes first. Was the phantom moving? I clamped a laser profiler to the bench and measured the frame while the array pinged. It was rock still. Was the stage shifting? I commanded it to the same position twenty times and measured where it landed. It repeated to within a few microns. Was the water changing? The thermal probe read a steady temperature, so the speed of sound wasn't drifting either.

That left the signal.

I pulled the raw echo data for a single element and looked at it directly, not the reconstructed image. A clean echo from a wire should be a single sharp pulse. Mine had a pulse and then, a fraction of a millisecond later, a smaller copy of the pulse, and sometimes a third. The copies weren't stable. They changed in size and spacing between scans.

I recognized it. The sound wasn't only traveling to the wires and back. Some of it was bouncing off the tank walls and returning along longer paths, arriving after the real echo and blurring it. In a loosely controlled tank, the stray reflections depended on tiny differences in the water surface, in how the gel settled, in where the beam grazed the frame. That was why the error wandered. The reconstruction was treating those late arrivals as real information, and each scan fooled it slightly differently.

"Registration noise," I said to the empty loft. The reconstruction wasn't registering the target consistently, because it couldn't separate the true echo from its own ghosts.

I had two options. I could change the tank, lining the walls with absorbing material and moving the phantom away from the reflecting surfaces. That would help, but a real patient wasn't a tank, and a scanner that only worked in a carefully padded basin wasn't going to be useful. Or I could fix it in the processing, so the array could tell the real echo from the late ones.

The second option was harder, and the right one. I did the first one as well, as a control, but I wanted the system to survive a messy world.

The array had many elements, and each element heard the echo from a slightly different direction. A true echo from a wire arrived at every element in a pattern that depended on the wire's position. A stray reflection from the tank wall arrived in a different pattern. If I could write a filter that recognized the pattern of a genuine echo, a spatial signature across the whole array, I could suppress everything that didn't match it.

I spent the next stretch of the afternoon on it. The filter weighted each element's contribution by how well its signal agreed with its neighbors under the expected geometry. Where the elements agreed, the signal was kept. Where they disagreed, in the late, scattered way that stray reflections did, the signal was attenuated. I also narrowed the time window around each expected arrival so the system stopped listening once the real echo had passed.

I coded it, compiled it, and ran the first test. The middle wire stopped wandering so much, but a faint bright smear appeared beside it. I looked at the data and realized I had set the weights too aggressively; the filter was suppressing parts of the true echo along with the noise. I eased the weighting and ran the scan again. The smear faded. The wire stayed.

Then I ran the full twenty-scan repeat. I had written a small script to overlay the results and report the spread of each wire's position across all twenty scans. I watched it work through the set, then read the numbers.

Before the filter, the middle wire's position had spread across about one and a half millimeters. After the filter, it spread across a little under a fifth of a millimeter. The outer wires had tightened to about the same.

It was a clear improvement. It was also exactly the kind of result I distrusted, because I had tuned the filter on this phantom and it was possible I had simply taught it to like this one gel block. So I swapped the phantom for a second one, a gel with the wires in different positions and a thin cylindrical void I had cast into it as a different kind of target. I changed none of the filter settings. I ran twenty scans.

The wires held within about the same spread. The void showed up as a dark circle where it belonged. When I overlaid the twenty scans, the circle's edge stayed within a fraction of a millimeter, the way a real structure should.

I tried one more thing: deliberately making it worse. I raised the tank's water temperature a few degrees, then let it cool, so the speed of sound changed while the scan ran. The filter handled it, though not perfectly. The reconstruction drifted slightly in the warm water, which told me I would need to correct for temperature in the next stage. I wrote that down.

It was early evening when I stopped. The loft was warm from the rack and smelled faintly of degassed water and electronics. I saved the filter's configuration, tagged it with the date and the test conditions, and typed the summary into the log.

_Registration noise traced to late tank reflections interfering with true echoes. Spatial filter across array plus arrival-window gating reduces target position spread from ~1.5 mm to <0.2 mm on two phantoms. Not tested: real tissue, moving targets, probe coupling variation, temperature drift beyond a few degrees. Phantom performance is not clinical performance._

I read the last line again, because it was the one I most needed to keep in front of me. Two clean gel blocks and a basin of water were not a patient. A scanner that found wires in a tank hadn't proven it could find anything useful in a person.

But it had cleared a real obstacle. Twenty scans now agreed with each other, and I understood why. That was enough to justify the next step, and the next step needed hardware I did not have.

I switched off the displays, closed the loft, and went downstairs to eat something.

---

"Don't look at the thing you want," Dolores said quietly. "Look at the thing next to it."

We were standing in the middle of a rack aisle at the liquidator yard, between two rows of shelving that reached nearly to the roof. The yard was a long converted warehouse on the edge of the industrial district, lit by strips of cold white light and cooled by loud, tired fans. The shelves held everything a laboratory or a small factory discards when it upgrades, from fabrication stages and test jigs to coils of cable as thick as my arm. A smell of old lubricant and dust hung in the air.

The server blades were on a pallet at the end of the row. Twelve of them, stacked in two columns, with a handwritten tag on the top blade. The tag was plastic, not paper, and the handwriting was a stylus scrawl: _Lab clearance. Tested OK._

"Tested by whom?" Dolores said under her breath.

"That's what I'm going to ask."

"Good. Ask it after you've looked at the fourth one down."

I pulled the fourth blade from the left column and turned it over. The connector edge had a faint brown discoloration on two of the contacts. When I held it up to the light, I could see a tiny scorch mark beside one pin.

"Thermal damage," I said.

"It's been run hot." She was already watching the man who had come out of the office toward us, a heavyset yard manager in a gray work tunic with a slate hung from his belt. "That's one for the seller, not you. Let me talk first."

I stepped back, which wasn't easy, and let her.

"Morning," the manager said. "You looking at the blades? Good lot. Came out of a university lab last week. Tested OK."

"The tag says that." Dolores held the scorched blade up so the connector edge caught the light. "This one's burnt. And I'd guess it's not the only one."

He glanced at it and shrugged. "Wear and tear."

"It's more than wear and tear, and you know it. How many of the twelve have you actually powered up?"

There was a pause. "I'd have to check."

"Check, then." She set the blade on the pallet. "We want to test each one before we pay. We'll run them on your bench. Any that fail come off the price."

He looked at me, perhaps hoping I would overrule her. I said nothing. Dolores didn't need me to.

We spent most of an hour at his test bench. I ran each blade through a power-up and a short stress cycle on a diagnostic stand he provided, and Dolores logged the results on her own slate in two columns, _good_ and _bad_. Seven blades passed cleanly. Two came up but threw memory errors under load. Three didn't power on at all.

"Seven good, two doubtful, three dead," I said.

"I'll take the seven and I'll take the two doubtful ones for parts," Dolores said, before the manager could speak. "At a price that reflects what they are."

She and the manager went back and forth for a while in the flat, practiced tones of two people who had done this many times. I watched her handle it with a mixture of respect and mild alarm. She never raised her voice. She knew exactly how much the dead blades were worth as scrap, how much the doubtful ones would sell for after a firmware reflash, and how much the manager would lose if the whole lot went back on the shelf. She gave him a clear picture of his own position, and he arrived at a better number on his own.

While they talked, I went to look at the arm.

The six-axis robot arm stood at the end of a different aisle, bolted to a low mounting plate and wrapped in a clear protective sleeve. It was an industrial unit, the size of a person's torso at the base, with a long reach and a controller cabinet that sat beside it on its own cart. A tag on the cabinet read _Fabrication cell, decommissioned._

I took the sleeve off carefully. The paint was scuffed at the wrist, and the base was streaked with old lubricant. I checked each joint by hand, rocking it gently to feel for play. The first four moved smoothly. The fifth had a faint roughness in its rotation, like a bearing with a speck of grit in it. The sixth was tight and clean.

I crouched and read the encoder data through the diagnostic port on the base, using my own slate. The position feedback on every joint looked healthy, but the fifth joint's encoder showed a small, repeating error that matched the roughness I had felt. That was a bearing, not a sensor. A bearing could be replaced.

Dolores had finished her negotiation and come up behind me.

"Is it worth it?" she asked.

"I think so. The fifth joint needs a bearing, and I'll have to recalibrate everything before I trust it. But the frame is sound and the reach is what I need."

"Did you check the cabinet?"

"Not yet."

"Check the cabinet." She crouched beside me and pointed at a seam on the wrist housing. "Somebody's resealed that. See the bead of compound? It's newer than the rest of the casing."

I looked. She was right. A thin, slightly uneven line of fresh sealant ran along the wrist seam.

"They didn't mention it," I said.

"They wouldn't. Ask for the service history."

The manager, when we asked, produced it from a drawer in the office, a stack of maintenance records on a slate. The wrist had been opened for repair six months earlier after a coolant leak in the cell. The repair log listed the new seals. It also listed, in a neutral line near the bottom, that the controller had thrown an overtravel fault twice before the cell was shut down.

"That's the other thing," I said to Dolores quietly. "Overtravel means it tried to move past its limit. Either the programming was bad or something mechanical let it."

"Can you find out which?"

"After I've got it back to the loft and can run it slowly under supervision. Until then, it doesn't power up anywhere near a person."

"Good." She turned to the manager. "We'll take it, but not at that price. You're selling it with a repair history and a known bearing problem."

It took another twenty minutes. In the end, the arm and the cabinet and the seven good blades and the two for parts, along with a used rack frame from the next aisle, came to a single combined price. It wasn't cheap, and it wasn't far from what I had estimated in my own plan. When I counted out the transfer on the yard's terminal, I felt the weight of it, not as a number but as a decision. It was a meaningful fraction of what I had set aside for the whole scanner project. If the arm turned out to be a lemon, I would have lost something I could not easily recover.

"It's the right call," Dolores said, watching me hesitate over the confirmation. "You know what you're buying. That's most of the battle."

"I wasn't going to say it wasn't."

"You were thinking it."

I confirmed the transfer.

We loaded the blades into the shop's flatbed in padded cases, laid the rack frame beside them, and strapped the arm to the bed frame on its mounting plate, then covered the cabinet with a sealed sheet. On the drive back, Dolores sat in the passenger seat with her slate on her knee, tallying the lot.

"Seven blades, two for parts, one arm, one rack frame. Not bad for a morning."

"You saved me a lot of money back there."

"I saved you from a man who was going to sell you scorched hardware." She watched the industrial district slide past. "You'd have found the burnt blade eventually. But you'd have paid for it first."

"You were right about the wrist seal."

"I've been looking at repairs for forty years. You learn what a hidden fix looks like." She glanced at me. "You don't mind that I took over?"

"I asked you to come so you would."

"You asked me to come so I'd stop worrying."

I couldn't say she was wrong. I kept my eyes on the road.

"It worked," I said.

She smiled faintly and looked out the window, and neither of us said anything for the rest of the drive.

---

The first thing I did when we got the hardware back was nothing at all. I left everything on the flatbed for twenty minutes, standing in the bay with Dolores and a hot drink, and decided in what order to touch it.

Dolores had gone home for the evening, with a promise to be back early. The bay was quiet. The only sound was the lift's coolant pump, which clicked softly as it cooled. I looked at the flatbed, then at the loft hatch, and then at the floor plan I had saved on my slate, and made the decision I'd been putting off for a week.

The shop would give up its back corner.

It was a bay corner I had been using for storage, three square meters of floor near the rear wall that held old fixtures and spare lift parts. It was close to the rear door, so I could roll equipment straight in from the lot. It was also directly below the loft, which meant I could run cabling through the existing chase without cutting any new holes.

I spent the first hour clearing it. The old fixtures went to the scrap bin, the lift parts to the parts rack, and the rest to a shelf Dolores had already cleared on her side of the shop. When the corner was empty, I measured it with the laser profiler, taking five readings along each wall. The floor wasn't quite level, and I shimmed a plate flat before I set anything on it.

The arm went there first.

I had no intention of powering it on. The arm sat on its plate, cabinet beside it, in a taped-off zone I marked on the floor with a bright composite strip. It stayed unplugged. A tag on the cabinet read _NOT COMMISSIONED. Do not power._ I attached a second tag to the controller's mains plug, because I knew myself well enough to know I might otherwise forget on a tired night.

Then I moved on to the part I had been looking forward to: making the loft a proper laboratory.

The blades had to go through quarantine first. I had built a wired inspection station on the bench for exactly this purpose. It was a small standalone terminal with no radios and no connection to the rack. Every piece of used hardware went through it before it touched anything I cared about. I powered each of the nine blades there, one at a time, the seven that had passed the yard's bench and the two doubtful ones, and wiped their storage and firmware to a known state using images I had built from my own source and verified. The previous owner's data, whatever it had been, went into the void. I didn't look at any of it.

Six of the seven good blades accepted the wipe and the reflash on the first pass. The seventh refused twice and took it on the third attempt, only after I reseated its memory module. It ran, but a blade that needs three tries and a reseat hasn't earned a place in the rack, so I set it aside for a longer validation run. The two doubtful blades, the ones that had thrown memory errors on the yard's bench, threw them again on my stand. I stopped trying to restore them and shelved them as parts donors. By the time I finished, I had six blades I trusted enough to put in the rack, one I might trust later, and two that would give up their power modules to keep the others alive.

The rack came next. I had bought a second frame at the yard along with the blades, a used but sound enclosure with adjustable rails, and I mounted it beside the first one against the loft's north wall. The two frames together took the wall's full length. I bolted both to the floor plate and braced the tops against the wall studs, so a stray knock would not tip either of them.

Power was the real constraint. The north circuit that carried the first rack could not carry the second, and I had already confirmed that. I called an electrician I had used for the shop two years earlier and had him install a dedicated subpanel in the loft. It cost more than I wanted. But I wanted the load isolated from the shop's equipment, and I wanted every circuit labeled and accessible. When he left, I ran my own tests on every outlet with the wireless leads before I plugged anything in.

The new blades went into the rack one at a time. I seated each against the backplane, checked the connector, and powered it up while watching the draw. The first rack's four blades and the second rack's six would eventually pull enough current that cooling mattered, so I handled that next.

The loft had no real ventilation. The old climate unit I had disconnected in the first week had been inadequate even when it ran. I mounted a duct along the ceiling beam, running from the rack bay to a vent on the exterior wall, and fitted it with a filtered fan assembly. The duct pulled hot air from the top of the racks and pushed it outside. A second, smaller intake drew air through a filter at floor level. I tested the airflow by holding a thin strip of film in front of each vent and watching it. It streamed steadily outward.

I added a thermal probe to each rack and tied them into the scheduler, with a rule I wrote into the data layer, not the locked core: if either rack passed a set temperature, the scheduler would pause every non-essential job. The rule was mine, written into configuration. Nothing in the specialists' immutable cores had to change.

The last piece of the evening was the one I cared about most.

The loft needed a perimeter. A physical one, and a clear one. I had already removed every radio from the equipment, but the room itself was still porous. The hatch was a gap. The vents were a gap. Even the power lines could in principle carry a signal, though not one I was worried about yet. Network isolation I already had: no radios, no uplink. What I could add now was physical access control and a modest attempt to limit stray emissions. None of it would make the loft a shielded enclosure, and I kept those three ideas separate in my head.

I built the perimeter in three layers.

First, I framed a thin partition across the loft between the lab zone and the shop-facing side, using composite panels lined with conductive mesh. I closed the gap at the hatch with a gasketed hatch frame and a latch I could lock from the lab side. The mesh formed a rough barrier around the rack area. It wasn't a shielded enclosure, and I didn't pretend otherwise. It was a deliberate, inexpensive precaution, enough to cut some stray emissions, stop casual interception, and remind me that the lab had a boundary.

Second, I put in the rule I should have formalized weeks ago: nothing crossed into the lab without passing the wired inspection station, and nothing left it except on the sealed storage module in my pocket. I wrote the rule into the loft's access log and added a second line below it: _Dolores is exempt from the rule only in the sense that she does not carry anything._ She had never carried anything up the ladder, but I wanted the record to show that I had thought about it.

Third, I took the vents. The air duct had to exit the building, and a duct is a hole. I fitted a conductive screen across the exterior vent, grounded it to the building frame, and tested it with a handheld field meter. The reading dropped to a level I could live with, which was not the same as zero. The screen reduced leakage at that one opening and did nothing for the rest of the building.

When I finished, it was nearly midnight. The loft was louder than it had been, with ten fans spinning at low speed and a steady stream of warm air moving along the duct. The partition and the gasketed hatch gave the room a different feel, enclosed and a little close, like a workroom in a ship.

I stood at the center of it and looked at what I had built.

It was not impressive. Two racks, a mesh-lined partition, a wired station on a bench, an unpowered arm in a taped-off corner downstairs. Six blades of questionable pedigree, running software I had written myself. A scheduler that now refused anything without a unit. A filter that made a tank of gel behave. Every piece was incomplete, and every piece depended on something I hadn't finished.

But it was organized. The shop was the shop again, with its bays clear and its parts sorted and its books balanced. The lab was the lab, closed and cooled, with a boundary around it that was crude but real. For the first time, the two halves of the building could be run without constantly stepping on each other.

I ran one final check. I opened a session on the scheduler and asked for the day's summary.

_Jobs completed: 4. Jobs failed: 0. Jobs rejected: 1 (missing unit, file 'test_batch_c', line 3). Rack A temperature: nominal. Rack B temperature: nominal. Inspection station: 9 devices processed, 2 rejected for rack use, 1 held for validation._

Four completed, one rejected for exactly the reason I had built the rejection for. I read the failed line and smiled, because the rejection was correct. The file was one I had written an hour earlier, and I had forgotten the unit again.

"Fine," I said. "That's the point."

I fixed the file and re-ran the batch. It passed.

Then I shut down the displays, locked the hatch from the lab side, and climbed down the ladder into the dark shop. The arm waited in its taped corner, silent and unpowered. The tool board held its outlines in the dim light. In the morning, Dolores would be at the counter with the week's ledger and a list of questions.

There was a great deal left to do. The arm's bearing needed replacing, and its controller needed a careful, supervised check before anything moved. The scanner needed a real gantry. The filter needed to face something harder than gel.

But the foundation was in place, and for tonight, that was enough.

---

### Author's Note

This chapter is about the unglamorous middle of building something. After the first chapter's quiet beginning, I wanted Kenji to run into the kind of problems that never make it into a triumphant montage: a unit mismatch that fools a perfectly obedient system, a delivery van that needs its loop flushed rather than just its pump replaced, a tank of water that insists on echoing. None of these are dramatic, but together they are the real texture of early engineering, and I wanted the reader to feel how much of progress is simply checking what you were told.

I balanced the technical scenes with the shop and the yard on purpose. Himura Auto is still how Kenji pays for everything, and Dolores is still the person who can look at a scorched connector and a fresh bead of sealant and know something he doesn't. I gave her the negotiation in the yard because that is where her experience matters most, and because Kenji's willingness to let her lead says more about him than another round of debugging would. The equipment he buys is used, flawed, and not yet safe to trust, and I wanted the chapter to treat it that way.

Kenji's progress here is real but modest. His scheduler is more reliable, his filter works on two gel blocks, and his workspace is better organized and better sealed. None of it makes the scanner a medical device. What it does is give him a foundation he can trust a little more than the one he had yesterday, which is how I think most good things actually get built.

Thank you for spending time and effort on my work. If you're interested in reading more of the finalized versions, you can visit my Patreon. The link is in my signature.