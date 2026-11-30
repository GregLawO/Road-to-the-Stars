**Chapter 4 — Establishing Akatsuki**

_Disclaimer: Road to the Stars is an unofficial fan work of fiction. Characters, companies, events, and technologies are fictional or used fictionally, and Mass Effect and its related properties belong to their respective owners. No claim of ownership is made._

---

“Your draft gives away more than you intend,” Gloria said. “You need to decide what you’re patenting and what you’re keeping confidential before I file anything.”

Gloria Castellanos had her dual-screen folio propped against the edge of my workbench, one panel showing the draft filing outline and the other showing a column of my own documentation, scrolled to a section I had labeled *Sensor Fusion — Registration and Weighting*. She wore a composite trench coat the color of wet slate, its magnetic placket sealed to the collar, and she had not taken it off since she climbed the loft stairs. I took that as a statement about the heating in the loft, or possibly about me.

“I don’t want to patent the calibration method,” I said. “I want to patent the architecture. The calibration method is how we make the architecture work in practice.”

“Then we agree. That is how we should describe it in the nonprovisional, because your documentation currently blurs the two.” She tapped the left panel with her stylus. “Page forty. You describe the fusion architecture, and then in the same paragraph you describe the phantom-derived weighting tables and how you tuned them. The provisional itself isn’t published. If we later file a nonprovisional application, that application will generally publish eighteen months from the earliest filing date. Anything we want the provisional to support has to be adequately described in it now.”

I looked at the paragraph. She was right. I had written it as one continuous thought because that was how I had built it: the structure first, then weeks of grinding the numbers into shape until the array stopped lying to me. Writing it down as a single story had felt natural. It also would have handed away the part that had cost the most.

“Split it,” I said.

“Split it. The application describes what the system does and how its parts relate: how the ultrasound returns, the optical depth data, and the tissue-impedance readings are combined into a single estimate with a confidence value. That’s inventive, it’s novel, and it’s something a patent can defend. The weighting tables, the phantom library, the error histories, the calibration sequence—those stay inside this building as trade secrets.” She looked up. “Which means they stay inside this building in a way I can demonstrate to a court. The legal side is manageable. Keeping those controls in place is your responsibility.”

“Access controls.”

“Access controls, logged handling, a written list of who has seen what. Right now the list is you and a server blade.” She said it without unkindness. “That’s actually a fine list. It will not remain a list of one.”

I pulled my slate toward me and made a note under the filing outline: *Separate architecture from tuning. Tuning data = trade secret register.* Then, because I knew what I wanted to ask and didn’t like how it would sound, I asked it anyway.

“What if we file broadly? Everything. Provisional applications on the transducer geometry, the closure head, the scheduling layer, the whole stack. Plant a flag on all of it.”

Gloria sat back on the stool, which was a mechanic’s stool and did not suit a trench coat, and gave me the look I was beginning to recognize as the preface to a no.

“A provisional gives you a priority date, but only for what it actually describes. If the closure-head section is thin, filing it now won’t protect the work you do later.” She scrolled back to the filing outline. “You’d also have to decide within twelve months whether to pursue it. That means more drafting and more fees. You don’t have the budget for five filings, and I’m not going to pretend that filing them is the same as protecting the inventions.”

“So one provisional. Sensor fusion.”

“One provisional on the sensor-fusion architecture. We can revisit the closure head when the design and disclosure are further along. I can prepare the first filing properly now. I won’t submit the others just to make the portfolio look larger.”

I wanted to file everything. It felt safer, even if some of the applications would be weak.

“Let me ask the harder question,” I said. “Suppose we do all of this. Patent, trade secrets, the register. What does it actually protect us from?”

“Lazy copying,” Gloria said immediately. “And honest competitors who want to avoid litigation. It won’t stop a well-funded company that reverse-engineers the device and buries you in fees defending the patent. Or an employee who walks out with your tuning data on a portable data key. Or someone who simply steals.” She tilted her head toward the dark server alcove at the back of the loft. “Which brings us to the thing you wanted to discuss and have been avoiding for the last twenty minutes.”

“I haven’t been avoiding it.”

“You’ve been standing between me and that door since I arrived.”

I had. I moved.

“I need someone who understands perimeters,” I said. “Physical and network. The loft is the only place the full system exists, and right now the security consists of a good lock and the fact that nobody knows it’s here. That stops being true once the incorporation filing creates a public company record with my name attached.”

“Agreed. Do you have a name?”

“You gave me one.”

“I gave you a name because she is the best consultant I’ve worked with on a case involving stolen design data,” Gloria said. “I did not say she’d work for you. She turns down a lot of clients.”

Kateryna Hrytsenko arrived at four that afternoon, on foot, and walked the length of Himura Auto’s frontage before she came through the door. I watched her do it on the shop’s street-side camera feed. She looked at the loading doors, the utility conduit, the roofline, the alley, the neighbor’s wireless node on the pole across the way. She was not tall. She wore a dark carbon-weave jacket with no markings and carried a single hardened slate in a shoulder sleeve, and when Dolores called up the stairs to say a woman was here about “the security thing,” her tone suggested she had already formed an opinion about the woman and was waiting to find out whether to revise it.

I came down to meet her. She did not offer to shake my hand until she had looked at the shop floor, the bay lifts, the stairwell, and the door to the loft.

“Mr. Himura. Ms. Castellanos tells me you build medical equipment and you’re afraid someone will take it.”

“I don’t think anyone is after it today. I don’t intend to wait until they are.”

“That gives me something to assess.” She extended her hand then. Her grip was brief and dry. “Before I agree to anything, I need to understand what you’re protecting and from whom. Not the technology. I don’t need to see it yet. I need to know what happens to you if it disappears.”

I told her. Not everything, but enough: the loft held the only complete system, the validation data existed in one place and one backup, and the incorporation filing would create a public company record with my name attached. I told her I had one employee in the building besides myself, who had worked the shop for longer than I’d been alive, and a part-time contractor or two whose access I had not yet formally defined. I told her I didn’t know what I didn’t know.

She listened without taking notes. When I finished, she said, “Where are the cameras?”

“Street side, the bay, the stairwell.”

“Where’s the data?”

“Loft. Isolated from the shop network. No outside connection.”

“Who decided it should be isolated?”

“I did.”

“Show me the boundary,” she said, turning toward the stairs. “I want to verify the separation before I assess the rest of the perimeter.”

“You can inspect the isolation boundary,” I said. “The server blade itself stays off-limits. No active probing and no access to the private systems.”

She looked at me for a moment. “I wasn’t asking to read your files. I need to verify that the boundary is real without crossing it.”

“That’s fine.”

She began the preliminary walk-through. I had expected a pitch, a list of credentials, or a fee schedule. Instead she spent ninety minutes in the loft, the shop, and the alley, ran a passive scan of wireless signals around the building, and asked three questions I could not answer: who had the keys to the shop before my mother died, whether the vendor who installed the street-side cameras kept remote service access, and what the building’s utility meter transmitted and to whom.

I wrote all three down.

When she finally came back to the workbench, Gloria had left, and the loft was quiet except for the low noise of the server blade fans.

“I can take a two-week assessment,” Kateryna said. “You’ll get written findings, ranked by exposure and cost. I’ll tell you what needs attention first and what can wait. If the work is outside my scope, I’ll say so.”

“Then you’ll stay on?”

“I haven’t decided that.” She closed the slate sleeve. “The assessment is one engagement. After I’ve seen the whole problem, we can discuss anything beyond it.”

“I was hoping to hire you now.”

“You were hoping to have the problem handled now. You don’t know enough about it yet.” She looked toward the server alcove. “You tell me what matters to you. I’ll decide how to test the perimeter outside that boundary. If you want to direct the assessment, find someone else.”

“Fair enough.”

“Also,” she said, pausing at the top of the stairs, “your isolation is better than most. Don’t get comfortable about it.”

She left without promising to take the longer engagement. I went back upstairs and added her assessment to the schedule, including the questions she had raised about the camera vendor and the utility meter. I had expected to leave the meeting with a security consultant. Instead, I had a list of things I needed to find out before I could even decide what the job required.

My slate chimed. It was Gloria: *Provisional draft in two days. After that we need an entity to own it. Walter is free Thursday. Bring your lease and your bank records.*

I wrote back: *Thursday.*

---

“Before we file, I need to settle the premises and the equipment,” Walter Pruitt said, setting two slates on the shop office table. One held the draft incorporation documents; the other listed transactions he wanted me to explain.

He had already reviewed the account records I sent him. He was a lean man in a gray synthetic suit, deliberate in the way he handled both his questions and his figures. “Who owns the building?”

“I do. My mother left me the house, the shop, and the equipment.”

“Then the company needs a proper lease,” he said. “And we need to separate the equipment from your personal property. Your records show purchases from one account, but they don’t tell me which items you intend to transfer.”

Gloria turned her folio toward me. “The corporation has to operate as a separate entity in practice, not just on paper. The lease, accounts, and asset records all need to agree.”

Walter brought up the premises schedule. “The company can lease the shop and loft from you. We’ll set a defensible rent and pay it from the company account. But I’m not going to list every machine as a company asset until we’ve identified who paid for it and how it’s being transferred.”

“Can we incorporate before that inventory is finished?”

“Yes. The initial cash contribution and the property schedule are separate matters. We can document the cash now and complete the equipment schedule item by item. Until then, don’t treat the company account as an extension of your own.”

“Does it matter that I’m the only shareholder?”

“It means no one else is checking you,” Walter said. “You’ll have to keep the records straight yourself.”

Gloria nodded. “Resolutions, minutes, separate accounts. They only work if someone actually writes them.”

I thought of the way my mother had kept the shop accounts. The records were never elaborate, but she could tell you where a part came from, which customer it belonged to, and whether it had been paid for. I had let that discipline slip while I was building the prototype. Walter had found the gap in less than an hour.

“Walk me through the structure,” I said.

They did. Akatsuki Technologies Inc. would be a C-corporation, registered in the state where the shop stood, with a single class of common stock to begin with. I would be the sole incorporator, sole director, and president. My initial cash capital contribution would be forty thousand dollars from my personal savings, documented before anything was filed in a signed commitment that Walter checked against my bank records and had me initial. The money itself would not move until the state accepted the filing, because until then there was no company to receive it. Shares would be issued afterward, as part of the organizational formalities, against that documented contribution. The contribution did not include the shop, the building, or the equipment; those remained separate property matters to be documented and handled individually. I had kept a separate personal reserve for living expenses and emergencies rather than committing everything I owned to the company.

Walter tapped the signed commitment. “This records the forty-thousand-dollar contribution we agreed to. Once the corporation is accepted, we transfer it and issue the shares against that record. Don’t change the figure without documenting it.”

He returned to the equipment list. The server blades, robotic arm, gantry mill, transducer array, and test equipment had all been bought while I was still using my personal account. I could identify most of the transactions, but I had not kept a separate schedule of what had gone into the prototype.

“Then we don’t guess,” Walter said. “We’ll match the purchases to the records and value each item before it goes on the company’s books. Some may be contributed. Some may be sold to the company. I’ll build the schedule from the records; you’ll need to confirm what actually belongs on it.”

“I can do that.”

“Bring me the original purchase records, not just your notes.” He marked the list for follow-up. “The filing doesn’t make that work disappear.”

I signed the incorporation documents with my old hardware key. Gloria had approved it for this filing only; it was not acceptable for routine corporate use. She had already ordered a replacement and wanted the old key retired within the week. Walter watched the signatures settle into the record with the attention of a man watching water rise in a gauge.

“There are recurring obligations after acceptance,” he said. “Annual filings, tax registrations, insurance, and payroll once you hire. Gloria and I will keep the calendar. You’ll keep the records, and they reach us before the deadline.” He gave me a brief, dry smile. “Including the purchases you make through the wrong account.”

Gloria submitted the filing at 2:40. We sat in silence while the state registry processed it. When the acceptance arrived, Walter said, “Congratulations,” in a tone suggesting he thought it was a prediction rather than a celebration. Then he opened the company’s account against the registry confirmation and had me authorize the transfer. The cash contribution left my personal account and appeared in the company’s a few minutes later, and he checked it against the commitment I had initialed and nodded once.

“Not done yet,” Gloria said. “Charter adoption, bylaws, share issuance, lease execution. Those come after we finish the thing you’ve been delaying.”

“The interlocks.”

“The interlocks,” she agreed. “You told me last week that one more safeguard was necessary. I want to see it, because I’m going to have to describe it accurately to an insurer.”

We went up to the loft.

The prototype sat where it had stood through weeks of work: the gantry frame, the transducer carriage, the bench-scale gel closure head, the phantom tank beside it. I did not stop to look at it as I might have a month earlier. I went to the safety cabinet instead, a gray composite enclosure bolted beside the gantry where the actuator power lines ran.

“Here’s the problem,” I said. “In the current system, the closure head’s power is gated by the treatment software. The software checks whether clinician attestation has been entered. If it has, it enables closure. If not, it doesn’t. That works, as long as the software is behaving the way I intended.”

“And if it isn’t?” Gloria asked.

“Then a bug, a corrupted memory block, or a bad update could enable closure without attestation. The only barrier is a software condition. That isn’t good enough. A medical device shouldn’t rely on the same code that makes the treatment decision to also enforce the limits on that decision.”

Walter looked at the cabinet. “So you’ve added something else.”

“A hardware chain.” I opened the cabinet. Inside, a row of relays sat in a line behind a sealed panel, each one wired in series with the closure head’s actuator power. “The closure head cannot receive power unless every relay in this chain is closed. Each relay is held closed by an independent monitor. One checks the attestation token state. One checks the force and depth limits from the sensor array. One checks the alarm state. The attestation token is only one of those conditions, and every monitor has to agree at the same moment. None of them is controlled by the treatment software. If any monitor drops out, its relay opens, power is cut, and the actuator can’t move.”

“Can the software override the relays?” Gloria asked.

“No. That’s the point. The monitors are part of the immutable core architecture. They’re locked at commissioning, and the relay chain is physical. There’s no instruction the software can issue that closes a relay a monitor has opened.”

“Show me,” she said.

I had prepared the demonstration the night before. The Engineering AI’s status line appeared on the terminal beside the gantry: *Safety chain monitors online. Attestation token: absent. Closure head power: disabled.* I keyed a command into the treatment software, a direct request to execute closure on the phantom wound. The software accepted it and passed it down to the actuator driver, exactly as it would have in any earlier version.

Nothing moved.

The terminal reported: *Closure request received. Hardware safety chain: attestation relay open. Actuator power withheld. Request logged.*

“Again,” Gloria said.

I forced the software to issue the command repeatedly, then in a loop, then with a modified flag that told the driver the attestation had been satisfied. Each time, the relay chain held. The actuator stayed cold. The only change was an increasing line count in the event log.

“And with attestation?” Walter asked.

Before I let it through, I set a simulated alarm condition on the bench panel and entered the attestation token with a test clinician key. The attestation relay clicked closed, loud in the quiet loft, but the status line did not report power. It read: *Attestation: satisfied. Alarm: active. Closure power withheld.*

“The token is one condition,” I said. “It isn’t the key.”

I cleared the simulated alarm. The alarm relay closed, the force and depth monitor reported within limits, and with every link in the chain satisfied at once, the status line changed. Closure power enabled. I ran a short closure on the phantom, then deliberately drove the depth reading beyond the force and depth limit. The second relay opened mid-run. The actuator stopped at once.

Gloria made no sound for a moment. Then she said, “I need that distinction in writing. The documentation must say that this is a safety interlock for the prototype and that it does not constitute clinical validation of any kind. I won’t let an insurer, a regulator, or a hospital read it as anything else.”

“I’ll state that the hardware chain enforces the prototype’s attestation gate. It doesn’t validate the treatment process or make the device clinically ready.”

“Understood. Keep that language in the safety documentation.”

Walter had moved closer to the cabinet. “How much did the additional hardware add to the prototype cost?”

“I haven’t finished reconciling the component costs. I can give you a figure once I’ve checked the invoices.”

“Then do that,” Walter said. “I want the relays and monitors listed separately in the asset schedule, with the invoices attached.”

After they left, I stayed beside the cabinet while the Engineering AI ran the safety-chain self-test again. The relays opened and closed in sequence. I checked the event log, then checked it against the physical indicators. The system had stopped my command exactly as designed. I saved the results with the prototype records and left the interlock enabled.

---

“Fifty thousand,” Leonard Brandt said, bringing the term sheet up on the wall display. “For forty percent.”

His offices occupied the upper two floors of a glass-composite tower downtown. The meeting room faced a transit tube junction, and he was silver at the temples, dressed in a tailored performance suit that managed to look relaxed. He had arranged the terms before we sat down.

“Walk me through how you reached it,” I said.

“Gladly.” He gestured, and the display expanded. “You have a prototype with a credible scanning method and an interesting treatment concept. You have no regulatory clearance, no clinical data from a real hospital, no hospital customers, and no product revenue. You have one founder, an inherited building, and a legal team of one attorney on a part-time retainer.” He glanced politely at Gloria. “No offense.”

“None taken,” Gloria said. “Please continue.”

“What I’m pricing is risk. The odds that any company in this position reaches the market are low, and I’m being asked to fund it before any of those odds improve. Forty percent reflects that. It also reflects what I bring: I know two hospital networks that will take my call, and I know how to read a regulatory timeline. You will need both.”

He was not wrong about the risks. The offer was expensive, but the money and contacts were real, and he had clearly considered what the company would need next. That made it harder to dismiss than a pitch built on promises.

Gloria slid her folio onto the table. “The term sheet includes a board seat, correct?”

“One of three. You’d hold the other two.”

“And protective provisions.”

“Standard ones. Approval rights over a sale of the company, a new share class, major budget changes, and key hires above a certain level.” He spread his hands. “I’m not trying to run the company. I’m trying to avoid being surprised.”

“With forty percent, you’d hold the largest outside block by a wide margin,” Gloria said. “You wouldn’t control an ordinary vote, but the protective provisions would give you a say over several major decisions. A future investor would have to negotiate around those rights.”

I asked Brandt a question I had been holding. “What happens if I disagree with you about the direction of the product?”

“Then we argue it through. You hold the majority, so ordinary operating decisions remain yours. But I wouldn’t invest without consent rights over a few major decisions. That’s what the provisions are for.”

“And if the product I want to build is slower and more expensive than the product you think the market wants?”

“Then I’d ask you to show me why the extra time and cost are necessary.” He leaned back. “Sometimes the founder is right. Sometimes he’s protecting a feature nobody will pay for. I’m not going to promise I’ll agree with you before I’ve seen the numbers.”

I glanced at the term sheet again. “The part I’m trying to protect isn’t a feature. It’s the decision about how much evidence is enough before this goes near a patient.”

Brandt studied me, then glanced at Gloria. “If the key-hire approval is what worries you, I can remove that. The budget and major product decisions still need protection. I can’t put fifty thousand dollars at risk and have no say when the schedule moves.”

“It isn’t one approval right,” I said. “The hardware interlock is a good example. I built it before we incorporated, and it still doesn’t make the prototype safe for clinical use. More requirements may emerge as we test. I need to be able to stop when the evidence says stop, even if I can’t put a date on when we’ll be finished.”

“I can work with defined safety gates and independent review,” he said. “I can’t agree to an open-ended delay with no standard for deciding when the work is done. I’m committing fifty thousand dollars, and I need a say in decisions that affect whether that investment has a chance.”

“I can commit to documenting the tests, getting outside review, and not putting it on a patient before it’s validated. I can’t promise in advance that the evidence will be enough by a particular date.”

Brandt nodded once. “Then you need to be sure the company can afford to do without my money.”

I looked at the wall display, at the single number that would have changed everything about the next twelve months. It could buy faster equipment, real salaries, and a first hospital introduction. It was a good offer. The company would probably move faster if I took it.

“I’m going to decline,” I said.

“You understand what that means for the company?”

“I do. We’ll have less equipment, fewer people, and a slower development schedule. I may have to put work on hold because I can’t pay for it.”

“You’re willing to accept that?”

“I don’t like it. But I’d rather accept the financial limits than take money on terms I already know I’ll resent.”

Gloria did not interrupt. Brandt looked at her, then at me, then at the wall display. After a moment he cleared it.

“What’s your alternative?”

“A state biomedical grant. We’re drafting the application now. It isn’t awarded, and I’m not going to pretend it’s certain. But it funds development without taking ownership.”

“Grant reviews are slow, and competitive.”

“I know.”

“If you get it, it will not be enough to hire the way you want to hire.”

“Also probably true.”

Brandt studied me for a moment. “I still think you’re underestimating how much capital this will take.”

“I may be.”

“That isn’t much of a defense.”

“I don’t have a better answer on the money.”

He gave a short nod. “All right. If the grant falls through, or if you decide you need a partner after all, call me. I can’t promise these terms will still be available, but I’ll take the meeting.”

“I appreciate that.”

He stood and offered his hand. “I hope you’re right about the slow decisions, Mr. Himura. I’ve seen people be wrong about them.”

On the transit tube back to Himura Auto, Gloria sat with her folio closed, watching the tunnel lights pass.

“I would have recommended taking it if we were looking only at the financing,” Gloria said. “Forty percent is a lot, but there’s no product revenue and no clinical data. His valuation wasn’t absurd.”

“I know.”

“You’ve rejected the money. Now we have to make the numbers work without it.”

“I’ll review the grant budget tonight.”

“Review the eligibility rules first. If we’re not eligible, there’s no point polishing the application.”

We rode the rest of the way without speaking. The grant application sat open on my slate. I had a draft, a deadline, and a clinician I had been meaning to see for a week.

---

Dr. Naomi Reyes read the safety documentation standing up, one hand braced on the edge of the loft’s inspection table, and she did not say a word for the first six minutes.

I had learned not to fill that kind of silence. She was a trauma surgeon who had agreed to advise a twenty-year-old with an inherited garage on the strength of a single demonstration and one very direct email, and she wore the same expression she must have worn reading an unfamiliar imaging study: patient, skeptical, and waiting for the finding that mattered. She was in her forties, with short gray-streaked hair and a clinical smock in a seamless antimicrobial weave that she had clearly worn straight from a shift.

“The relay chain,” she said at last. “Show me what happens when it opens during a closure. Not before. During.”

“The actuator loses power. It stops where it is.”

“Where it is.” She looked at me. “Which may be halfway through a closure on a living patient.”

I had not framed it that way. On the phantom, a stopped actuator meant a stopped test. On a patient, it meant a wound half sealed by a machine that had just decided something was wrong and gone dead.

“I treated loss of power as the safe state,” I said. “The actuator stops, so it can’t continue doing damage.”

“That may be acceptable for a machine tool. It isn’t enough for a patient.” She kept one finger on the diagram. “If it stops halfway through, the wound may be partly sealed and the gel may already be curing. The patient could be anesthetized. The clinician has to take over, but what condition are you leaving the wound in when that happens?”

I thought about it. “Irrigation and pressure maintained. The closure head retracted to a clear position. An alarm to the clinician with a specific reason code. Nothing that further disturbs the wound.”

“Those are the things the system has to preserve while it’s stopped.” She tapped the documentation. “The interlock should still cut actuator power. I’m not asking you to weaken that. But you need a separate way to manage the wound and make the clinician aware of what happened.”

“I hadn’t defined that yet,” I said. “And the prototype can’t do any of it. When the veto cuts power, the head stays wherever it stopped. It can’t retract with nothing driving it.”

“Then you can’t use the same power path for retraction. It needs an independent mechanism, and it must not be able to override the veto.” She looked at the prototype. “I’m not telling you how to engineer it. I’m telling you what I would need to see before I would consider this for a patient. It isn’t in your current design.”

I wrote it down at once: *Future design requirement, not in prototype: clinical hold state. Separately engineered and validated, independent means of operation, cannot defeat the veto. Retract, irrigate, hold pressure, alert with reason code.* Then I asked the question I needed answered. “What else are you seeing that I’m not?”

She scrolled back through the documentation. “Three things. First, false trips. If the force monitor is too sensitive, the veto fires on ordinary tissue variation, the clinician is interrupted, and by the third interruption they stop trusting the device. Second, the attestation token. You’ve built a gate that requires a clinician to confirm they’ve examined the wound. I like that. But the confirmation process may be too cumbersome for routine use. I don’t know that yet. We need to test whether repeated use turns the confirmation into a rote sequence. I need the confirmation to reflect an actual examination.”

“And third?”

“Third, your proposal keeps measuring how much time the device saves.” She looked up. “That matters, but I also need to know how often someone has to watch it. If a nurse has to keep checking the screen while doing everything else, you haven’t made the shift easier. You’ve added another thing they can’t afford to miss.”

I had been measuring task duration because it was easy to quantify. I hadn't measured how often a clinician would have to look away from the patient to check the device.

“So I should be measuring how often it needs a person, not how long it takes,” I said.

“And whether the alert is worth interrupting someone for. If it calls for help too often, staff will start treating every alert the same way. You need to know which interruptions are necessary and whether the system can tell the difference.”

“What would you want it to do?”

“I don’t know yet,” Naomi said. “That’s why I’m here and not just reading your slides.”

We went through the prototype together. I showed her what it could do: scan a simulated wound, estimate depth and boundary, recommend a closure approach, and, when attestation was present and every interlock satisfied, seal a bench-scale wound in a phantom. I also told her, without being asked, what it could not do. It had never touched a living patient. It had not been tested on infected tissue, deep tissue, or anything that moved. Its scan estimates carried error I could characterize on phantoms and could not yet characterize on people. Its confidence values were real, but I did not yet know what they meant clinically.

Naomi glanced up from the test results. “That’s useful. I can work with limits I can see. I can’t advise you around claims you haven’t tested.”

“I don’t want you finding out about them after you’ve agreed to help.”

“Keep that standard in the grant application.”

That left the practical matter I had been dreading, the one Gloria had made me put on the agenda.

“I want to talk about compensation,” I said. “You’re giving this company clinical judgment it can’t get anywhere else, and I can’t pay you what that judgment is worth.”

“I know what my time costs.”

“I’d like to propose a capped monthly retainer for a defined number of hours, with any additional work approved in advance. I’d rather have a smaller arrangement we can both keep than a larger one that collapses the first time we run short.”

Naomi considered it. “You’re capping my fees.”

“I’m capping what the company commits to each month. If we need more work, we agree to it in advance. I can’t promise to pay more than the company can sustain, and I don’t want you doing unpaid work because I was optimistic.”

“At least you’re telling me what the company can afford.”

“I’d rather start with an arrangement we can honor.”

She looked at me for a moment longer. “The cap is acceptable. But it covers my scheduled hours, not the importance of what I find. If I tell you a safety issue needs more work, you can’t argue that it falls outside the retainer and treat the issue as settled.”

“If the work needs doing, we either fund it or pause the project. I won’t ask you to approve something because the budget is tight.”

“I’ll advise on the design and the clinical workflow. That is not an endorsement, and it isn’t permission to use this on a patient. We’re nowhere near that.”

“I understand.”

“Keep that distinction in the grant material. I don’t want my name used to imply that the prototype has been clinically cleared.”

“It won’t be.”

“The clinician attestation stays in the design. I’ll review how it fits the workflow, but I’m not signing off on the device.”

She collected her slate and her coat. At the top of the stairs she turned.

“Send me the workflow as it stands,” she said. “Not the presentation version. I want every step the clinician has to take, including the ones you think are obvious. I’ll mark where I think the design is asking too much of them.”

After she left, I added the clinical hold state to the engineering requirements and marked it as a prerequisite for any patient-facing evaluation. I also added her request for a complete workflow review. The hardware veto had passed its bench tests. That did not settle what happened to the patient when it activated.

---

“The charter and bylaws are ready,” Gloria said. “I found one more problem in the lease description. Fix that, and we can complete the organizational documents.”

On Tuesday, five days after the incorporation filing, Gloria opened the final charter beside the lease. Walter joined by link from his office, his accounting slate propped in front of him.

“What’s the correction?” I asked.

“The lease names the shop and loft, but not the shared stairwell or the loading apron. The company uses both. They need to be included.”

“I’d be arguing with myself.”

“It’s cheaper to add two lines now,” Walter said over the link.

I read the revised lease language and approved it. Gloria sent the final version to my hardware key, the new one, which had arrived on Friday, and I signed. A moment later the company’s signature followed, then Gloria’s attestation, then the digital countersignature that made the document binding. I had signed as an individual and as the president of a corporation that was now, for legal purposes, a separate party from the person who had just granted it a lease. The strangeness of it lingered.

“That’s the lease,” Gloria said. “Now the charter. Read the resolutions before you sign.”

I worked through the resolutions. They adopted the bylaws, appointed me to the corporate offices, set the fiscal year, confirmed the bank account, and authorized the operating accounts. The final resolution issued my founder’s shares against the contribution documented before filing. Gloria stopped me at the ownership language and asked me to read that section aloud.

“You want the ownership language read into the record?” I asked.

“I want you to understand exactly what you’re approving,” Gloria said. “The record can show that too.”

I signed each, and each acknowledged itself with a small chime from the terminal. Walter said, “The organizational work is complete. The company can now operate as a separate legal entity.”

Gloria closed her folio. Walter moved to the next item on his list. From the front office came Dolores’s voice, followed by the brief laugh of someone answering her. A bay lift cycled below us, and a customer’s truck was charging on the apron. The shop had not changed while we were signing documents. I was the one who now had to account for it differently.

Upstairs, the Engineering AI was running the gantry calibration. It had started an hour earlier, after the last of the safety-chain self-tests passed, and the status feed on my slate showed it moving through the sequence without needing me. *Axis X: within tolerance. Axis Y: within tolerance. Carriage backlash: within tolerance. Cycle 4 of 6 complete.* It was the first time since I had assembled the machine that I was not watching it work, and I noticed the absence of the old tension in my shoulders.

Walter checked the final entry.

Gloria had filed the sensor-fusion provisional after the state accepted the corporation. The filing receipt was in Akatsuki’s legal records. The weighting tables, phantom library, error histories, and calibration sequence remained outside the application under restricted access. Walter reviewed the remaining financial calendar and set the first quarterly review. He would reconcile the equipment schedule against the purchase records over the next month.

“And the grant application,” Gloria said. “Draft due in three weeks. I’ll help with the legal sections. The clinical narrative has to come from you and Dr. Reyes.”

“She’s already sent me comments.”

“Then use them in the next draft.” Gloria closed the final panel. “Kateryna’s assessment is due next week. Don’t assume you know what she’ll recommend until you’ve read it.”

I closed the charter. The provisional receipt was already in the legal file; the prototype still had no clinical data or regulatory clearance. Its only successful closures had been on phantoms under controlled conditions.

“What comes next?” I asked.

Gloria considered the question. “Regulatory classification first. The scanner and the treatment head may be treated differently. I need a list of what the prototype can demonstrate now, separate from what you intend to develop later.”

Walter added, “And we need to know what that work will cost before you commit to it.”

They left a little after five. Walter’s link closed first. Gloria reminded me to keep the new hardware key separate from the shop key and went downstairs.

The gantry finished its sixth calibration cycle while I was still at the workbench. The Engineering AI posted the results. I checked the tolerances, saved the report, and opened Naomi’s notes beside the regulatory outline. Her hold-state requirement was not a refinement I could leave until the next version. It affected what the machine was allowed to do when something went wrong.

I moved it into the current engineering work list and sent Gloria a message asking her to include it in the grant’s development scope. Then I opened Walter’s asset schedule and began matching the first equipment purchases to the account records.

---

## Author’s Notes

Chapter 4 is where Kenji begins turning a working prototype into an actual company. The legal, financial, security, and clinical work matters because each specialist has a different responsibility, and none of them can simply take Kenji’s word that the work is ready. Their advice changes what he can do next, not just what he understands.

I kept the chapter’s five-scene structure, but let the specialists’ judgment change two planned outcomes: Kateryna agrees to a two-week assessment rather than joining the company, and Gloria limits the patent work to a single provisional. Walter separates incorporation from the unfinished equipment inventory. Brandt makes a credible case for his investment, and Kenji accepts the cost of refusing it. Naomi agrees to advise but makes clear that advice is not clinical approval.

Akatsuki ends the chapter incorporated, but not finished. The prototype remains unvalidated, the company is short of money, and several important obligations are still open. The next stage depends on whether Kenji can turn the specialists’ requirements into work the company can actually complete.

Thank you for spending time and effort on my work. If you're interested in reading more of the finalized versions, you can visit my Patreon. The link is in my signature.