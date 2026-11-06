# FAQ

**Does the app tell me a course is safe?**
No, and it never will. It tells you a plan *passes the app's layout checks*: stations fit inside the room with their required free space, avoid the obstacles you marked, and use gear you said you own. It cannot see your floor, your furniture's stability or how your child is doing today. An adult inspects and supervises. See [Safety](Safety).

**Why is there no AI?**
A text model cannot reliably enforce geometric intersections, inventory counts, clearance or equipment rules, and repeated calls cost money. The generator is rules-based and repeatable. AI may later supply themed wording over already-validated templates, but may not invent movements or override a safety rule (ADR-0003).

**Why no accounts or sync?**
Most households need a quick, private tool. Rooms and gear are small structured data that fit in the browser. A backend would add cost, complexity and data-governance questions before the core idea is proven (ADR-0001).

**Where is my data?**
In your browser, on your device. Clearing browser storage removes it, which is why export/import is part of the MVP ([US-030 (#68)](https://github.com/austinthedeveloper/kids-course/issues/68)). The app does not ask for a child's name, birth date, photos or location.

**If it is local-first, why is it hosted on Azure?**
Azure only serves the app's files, the same way any website is served. Nothing you enter is sent there. See [Hosting and deployment](Hosting-and-Deployment).

**Why do I have to measure my room and gear?**
Because a guess could put a station where it does not fit. The app never assumes an unknown size is zero or that an item fits; it asks for an estimate or leaves the item out.

**What if nothing fits?**
The app says so, names the limiting constraint and suggests what to change: fewer stations, different gear, freeing space or another room. It does not fake a layout.

**What is unlimited mode?**
For a large open area you do not want to draw. You get an ordered list of activities for your gear, with a clear notice that placement and clearance were not checked.

**What age is it for?**
The supported age bands are not decided yet ([Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22)). Whatever they are, age only filters a reviewed catalog; the adult decides readiness and can skip any activity.

**Can I use a photo of my room?**
Not in the MVP. It is a later idea, and even then a photo would only produce a draft that you confirm and correct by hand ([US-021 (#88)](https://github.com/austinthedeveloper/kids-course/issues/88)).

**Will the same inputs give the same course?**
Yes. The same room, gear, settings, seed and generator version produce the same layout, so problems can be replayed exactly.
