# Wire Lion Engineering Club — research notes

Read on 2026-12-03 from https://www.wirelionengineering.com/ (https://wirelionengineering.com/ redirects there). Quotes are copied verbatim from the site or its tech-doc PDFs. Raw pages are in `pages/`, images in `images/`.

No page was named "jack-o'-lantern". The pumpkin project is **Hollow Hive Animatronic Pumpkin** (`/projects/hollow-hive`).

## What the club is

- School: **University of Colorado Colorado Springs (UCCS)**. Footer: "Wire Lion Engineering Club · University of Colorado Colorado Springs" and "© 2026 Wire Lion Engineering Club. Student organization at UCCS."
- Meta description: "Wire Lion is a student-led electrical & computer engineering club at UCCS. Hands-on circuits, Arduino, soldering, digital systems and FPGAs, for every skill level."
- Home page hero: "UCCS // ELECTRICAL & COMPUTER ENGINEERING. WE MAKE REAL ENGINEERS. Circuits, microcontrollers, code, and real builds for every skill level, from first solder joint to FPGAs." Spec sheet: Founded 2025, 60+ members, 4 builds shipped.
- About page:
  > The Wire Lion Engineering Club at the University of Colorado Colorado Springs (UCCS) is a student-led organization dedicated to fostering innovation, collaboration, and hands-on learning in electrical and computer engineering. Founded in 2025, the club brings together students with a shared passion for circuit design, microcontrollers, programming, and applied engineering projects.

  > Our mission is to create an inclusive environment where members of all skill levels, beginner to advanced, can gain practical experience, strengthen technical knowledge, and build leadership skills. The club provides opportunities to work on projects ranging from simple logic circuit builds and Arduino applications to more advanced digital systems and FPGA designs.

  > Beyond technical growth, the Wire Lion Engineering Club emphasizes teamwork, problem-solving, and professional development. Members collaborate on real-world inspired projects, prepare for competitions, and network with peers, faculty, and industry professionals. With over 60 members and a growing base of active participants, we aim to inspire future engineers by connecting classroom theory with practical application.
- Contact: "1420 Austin Bluffs Pkwy, Colorado Springs, CO 80918. Daniel Bustos, President & Primary Contact." Instagram: https://www.instagram.com/wire.lion.uccs/. Membership via Mountain Lion Connect: https://mlc.uccs.edu/organization/ecestudentsclub
- Officers (Team page): Daniel Bustos (President), Michael Smith (Vice President), Lerry Lara (Secretary), **Kaeden Wellman (Director of Marketing & Communications)**, Lakshita Kabade (Director of Social Media & Engagement), William McGinley, Jake Marlett, Ben Foronda (Club Officers). Faculty Advisor: Leslie Tekamp.

## Kaeden Wellman's roles

No dates are given for any role.

| Role | Where |
|---|---|
| **Director of Marketing & Communications** (officer) | Team page |
| Project lead, 4-Way Traffic Light Intersection | Team page bio only (the project page credits "Built by a Wire Lion team" and lists no names) |
| Designer and developer of the club website | Team page bio |
| Project Team member (with Jonathan B.) and Technical Report author, Hollow Hive | Hollow Hive page + PDF |
| Schematic; Soldering & Assembly; Technical Documentation, HU-001C | HU-001C page + PDF |
| Soldering & Assembly; Technical Documentation, Light-Activated Alarm | Light alarm page + PDF |

Full bio from the Team page (READ BIO popup), verbatim:

> Kaeden is a first-year Electrical Engineering student at UCCS, a Division II hurdler on the track and field team, and an officer of the Wire Lion Engineering Club. His interests include embedded systems, electronics, and web development, especially projects where hardware and software have to work together. He has kept a notebook of invention ideas since he was a kid and taught himself web development, app development, and 3D rendering to start building them, including a motion-controlled lightsaber game that streams sensor data from a CircuitPython board into a browser.
>
> At Wire Lion, Kaeden served as project lead on a four-way traffic light intersection, wired and coded on an Arduino to run a full red, yellow, and green cycle. He is also the designer and developer behind this website, wire animation included. He wants Wire Lion to be a place where students show up with an idea, find people to build it with, and walk away having made something real.
>
> For Kaeden, the best part of engineering is watching an idea leave the page. Plenty of the sketches in his invention notebook started as a few lines and a question mark, and engineering is what turns them into a circuit you can wire, code you can run, and a device you can pick up and hand to someone else. He is happiest at the moment a project stops being something he can only describe and becomes something people can actually see, touch, and use.

Bio in the Hollow Hive PDF (p. 9), verbatim:

> Kaeden Wellman is a first-year Electrical Engineering student and Division II track athlete at the University of Colorado Colorado Springs. On Hollow Hive, he led system integration across the Raspberry Pi and ESP32, from the serial link and power wiring to hardware testing. He aims to work where electrical and software engineering meet, with a growing interest in AI and machine learning, from computer vision to WiFi sensing.

## Projects

The site lists four, all marked COMPLETE. Only Hollow Hive has a date.

### 1. Hollow Hive Animatronic Pumpkin (the jack-o'-lantern project) — Kaeden credited

- URL: https://www.wirelionengineering.com/projects/hollow-hive
- Tags: HALLOWEEN COMPETITION · ADVANCED · ★ 1ST PLACE. Tech tags: RASPBERRY PI ZERO 2 W, ESP32, PYTHON, UART, SERVOS.
- **Date:** 2026 Halloween competition; last recorded test October 29, 2026. PDF: "First Place, Wire Lion Engineering Club Halloween competition, October 2026 (as stated by the club's competition organizer)."
- **Credits:** Project Team: Kaeden Wellman · Jonathan B. Technical Report: Kaeden Wellman. (PDF: "Original technical report author: Kaeden Wellman"; "Original report team member: Jonathan B.")
- **Kaeden's part (PDF):** "he led system integration across the Raspberry Pi and ESP32, from the serial link and power wiring to hardware testing." He also wrote the technical report.
- **Summary:** "A reactive animatronic pumpkin with animated eyes, ultrasonic sensing, and Raspberry Pi to ESP32 motion control. First place, 2026 Halloween competition."
- **Overview (site):**
  > Hollow Hive began as a reactive animatronic pumpkin for the Wire Lion 2026 Halloween competition, where it took first place. A Raspberry Pi Zero 2 W drives two round eye displays and reads an HC-SR04 distance sensor, then sends text commands over UART to an ESP32 that controls the leg and sway servos and the lift and head-spin motors. After the competition, the team reused the electronics in a standalone robot. At the last recorded test (October 29, 2026) the eyes, automatic startup, the Pi-to-ESP32 command link, and leg positioning were working; distance forwarding, face tracking on the Pi, and the lift encoder were still in progress.
- PDF title: "HOLLOW HIVE — Distributed Raspberry Pi and ESP32 Animatronic Robot — FIRST PLACE | 2026 HALLOWEEN COMPETITION | UCCS". PDF background: "A student-built animatronic pumpkin designed to notice and react to visitors, later developed into a standalone robot." Objective: "The team, Hollow Hive, set out to build a pumpkin that notices people and reacts to them. After the competition, the pumpkin shell was retired and the electronics were reused as a standalone robot." The cover photo alt calls it "a large orange 3D-printed pumpkin with two round display eyes and an ultrasonic sensor on top".
- **Specs (site):**
  - COMPUTE: Raspberry Pi Zero 2 W (eyes, sensing, commands)
  - DISPLAYS: Two 1.28" GC9A01 round SPI displays, 240 × 240, 12.5 fps
  - SENSING: HC-SR04 ultrasonic; Camera Module 2 for face tracking (tested on laptop)
  - MOTION: ESP32 DevKit V1; two MG995 servos; two N20 encoder motors
  - MOTOR DRIVER: TB6612FNG dual channel at 12.0 V
  - LINK: UART, 115200 baud, one-way Pi → ESP32
  - POWER: 2S LiPo 7.4 V 2200 mAh, 12 V boost, 6 V buck, 10 A fuse; Pi on 5 V 2.5 A adapter
- **How it works (PDF "Theory of Operation", condensed but in its wording):**
  - Architecture: "The design separates display and sensing work on a Raspberry Pi from time-sensitive actuator control on an ESP32." "The boards share a ground and use a one-way command channel in the tested configuration."
  - Eyes: "Two GC9A01 displays share SPI data, clock, data/command, and reset signals; each has a separate chip-select (CE0 and CE1). A Python graphics loop draws an eyeball with Pillow, transforms it with NumPy into RGB565 format, and sends matching frames to both screens. The idle motion changes gaze position every 0.4–1.8 seconds, recenters approximately 30% of the time, and blinks every 2–6 seconds. A system service launches the eye program when the Pi boots." Verified: 12.5 frames/s, auto-start about 40 s after power-on.
  - Sensing: HC-SR04 on the Pi, Echo through a 1 kΩ / 2 kΩ divider. "The ultrasonic Python script can optionally send whole-centimeter values as 'DIST n' UART messages... A range below 100 cm is configured to initiate the automatic wake behavior; inactivity for 10 seconds is configured to return the robot to rest." Face tracking: "A Camera Module 2 and OpenCV Haar-cascade face detector were chosen for directional tracking on 320 × 240 grayscale frames", tested on a laptop only. "The earlier OV7670 + Arduino Uno route was dropped because memory was insufficient for the intended frame buffer."
  - Pi-to-ESP32 link: Pi GPIO14 (pin 8) → ESP32 GPIO16 (RX2), shared ground, 115200 baud, newline-terminated text commands. Commands: STAND / SIT (7° / 133°), SWAY 0–3, LIFT 0–100, SPIN -180…180, DIST n; AUTO 0/1, MOTOR L/S n; HOME, STATUS / STOP.
  - Legs/sway: "Two MG995 servos manage leg extension and side-to-side sway. The ESP32 outputs 50 Hz control pulses using 14-bit LEDC resolution. The leg target transitions gradually at 90°/s."
  - Lift/head spin: "Two 12 V N20 worm-gear motors use the dual-channel TB6612FNG driver: one raises the top assembly and one rotates the head. Encoder interrupts track movement, and a 10 ms loop moves a target setpoint toward the requested position." Head limited to ±180° to reduce cable twisting.
  - Power: "A 2S LiPo powers the motion subsystem through a 10 A fast-blow fuse and an on/off switch. A boost converter was set to 12.0 V for the motor driver; a buck converter was set to 6.0 V for the MG995 servos. The Pi was supplied by a separate 5 V, 2.5 A wall adapter."
  - Source files named: pumpkin_esp32_v4.ino, ultrasonic.py, link_test.py (in archive); round_eyes.py and emotions.py "still stored on the Pi".
- **Build steps (site):** 1) Assemble power with motors disconnected; measure the 12.0 V and 6.0 V rails and verify polarity and fuse. 2) Start the Raspberry Pi and confirm both round displays animate after boot without undervoltage or Wi-Fi dropouts. 3) Share ground, connect Pi TX (GPIO14, pin 8) to ESP32 RX2 (GPIO16), and send STAND, SIT, and STATUS. 4) Confirm the servos reach the 7° stand and 133° sit setpoints with the mechanism clear. 5) Add external pull-ups on lift encoder inputs GPIO34/35 and measure real travel counts. 6) Run the ultrasonic script with its serial option and confirm DIST values reach the ESP32. 7) Then validate camera tracking on the Pi, head spin, automatic wake, and continuous sway.
- **Debug log (site):**
  - Pi lost Wi-Fi when powered from a laptop USB port: a 5 V, 2.5 A wall adapter fixed it
  - Commands reached the ESP32 but replies never reached the Pi: switched to one-way commands; a blank first line and filtering nonprintable characters fixed initial noise
  - Distance readings never reached the ESP32: send option, UART wiring, and port ownership still being traced
  - Leg STAND and SIT directions took two firmware revisions to get right
  - Lift encoder reported only two counts: GPIO34/35 have no internal pull-ups, so external 10 kΩ pull-ups are the next fix
  - Face tracking worked on a laptop with simulated displays but not yet on the Pi Zero 2 W
- **Concepts:** Power budgeting; GPIO capabilities; Testing links separately; Simplifying before integration; Keeping wiring notes current. (PDF adds: "The initial gimbal motor concept was replaced with N20 motors, reducing control complexity.")
- **Status table (PDF, Oct 29, 2026):** Animated eyes: Verified. Visitor detection: Partial. Serial commands: Partial. Leg/sway: Partial. Lift/head spin: Incomplete. Power: Verified setup.
- **YouTube:** embedded "DEMO VIDEO" ("WATCH IT RUN"), titled "Hollow Hive demonstration": https://www.youtube-nocookie.com/embed/BGYTVnDWbCk?rel=0&modestbranding=1&start=22. The PDF links https://www.youtube.com/watch?v=BGYTVnDWbCk&t=22s
- **Tech doc:** https://www.wirelionengineering.com/docs/wire-lion-hollow-hive.pdf (saved as `pages/docs_wire-lion-hollow-hive.pdf`, 9 pages)

### 2. 4-Way Traffic Light Intersection — Kaeden is project lead per his bio, not credited on the project page

- URL: https://www.wirelionengineering.com/projects/traffic-light-intersection
- ARDUINO BUILD · INTERMEDIATE. Tech: ARDUINO, C++, LEDs, WIRING. No date. "TECH DOC COMING SOON".
- Summary: "A scale-model four-way intersection with four Arduino-controlled traffic signals, built by a club team."
- Description: "A team-built scale model of a four-way intersection: four powered traffic signals coded on an Arduino to run a coordinated red / yellow / green cycle, set on a hand-finished base with painted crosswalks, sidewalks, trees, and buildings (and a small gold mountain lion keeping watch on the corner)."
- Credits on the page: "Built by a Wire Lion team" (no names). Kaeden's bio says: "Kaeden served as project lead on a four-way traffic light intersection, wired and coded on an Arduino to run a full red, yellow, and green cycle."
- About gallery has a related photo: "Members presenting the traffic light intersection model to an audience" (PROJECT DEMO, `meeting-2108.webp`).

### 3. HU-001C Handheld Game Machine — Kaeden credited

- URL: https://www.wirelionengineering.com/projects/hu-001c-game-machine
- SOLDERING KIT · BEGINNER. Tech: STC15F2K60S2 MCU, LED MATRIX, THROUGH-HOLE, SOLDERING. No date.
- Summary: "An '80s-style handheld game machine, soldered, assembled, and debugged from a kit."
- Description: "A DIY handheld gaming system built from the HU-001C Funny Game Machine kit. A programmed STC15F2K60S2 microcontroller reads five push buttons and drives an LED dot-matrix display, a three-digit numeric display, and a buzzer to run several retro-style games. Members identified parts, read the supplied circuit references, soldered the board, fit the clear case, and tested the finished system. The club assembled and tested an existing kit; PCB design and game firmware were outside this build's scope."
- Specs: STC15F2K60S2; 5 push buttons; LED dot matrix, 3-digit display, buzzer; AAA battery pack (micro-USB socket included).
- Credits: Project Manager: Daniel Bustos. Project Leaders: Ben Foronda, William McGinley. Schematic: Noah Karavatakis, Leah Greenberg, **Kaeden Wellman**, Lerry Lara, Antonio Magana, Connor O'Boyle, John Johnson, Alex Flaherty. Soldering & Assembly: (same eight) + Riley Snyder, Devin Cook, William Hester. Technical Documentation: William McGinley, **Kaeden Wellman**, Antonio Magana, Noah Karavatakis, Alex Flaherty. Additional Contributors: Logan Hammond, Matthew Smith Baker, Cade Kennedy, Other Wire Lion members.
- Tech doc: https://www.wirelionengineering.com/docs/wire-lion-hu-001c-game-machine.pdf

### 4. Light-Activated LED & Buzzer Alarm — Kaeden credited

- URL: https://www.wirelionengineering.com/projects/light-activated-alarm
- SENSOR CIRCUIT · BEGINNER. Tech: PHOTORESISTOR, NPN / PNP BJT, 3 V, SOLDERING. No date.
- Summary: "A 3 V light-sensing alarm that lights an LED and sounds a buzzer, with adjustable sensitivity."
- Description: "A 3 V light-activated alarm that detects changes in ambient light and responds with an LED and a buzzer. A 5516 photoresistor and 10 kΩ potentiometer set the bias on an 8050 NPN transistor; when light crosses the chosen threshold, Q1 pulls its collector low, lighting the LED and switching an 8550 PNP high-side transistor to sound the buzzer. Members went from a printed schematic and parts kit to a soldered, working PCB."
- Credits: Project Management: Daniel Bustos, William McGinley. Schematic: Lerry Lara, Antonio Magana, Noah Cromwell. Soldering & Assembly: Lerry Lara, **Kaeden Wellman**, William Hester, Antonio Magana, Riley Snyder, John Johnson. Technical Documentation: Lerry Lara, **Kaeden Wellman**, William Hester.
- Tech doc: https://www.wirelionengineering.com/docs/wire-lion-light-activated-alarm.pdf

## Who built the website

- Only credit found is in Kaeden's Team-page bio: "He is also the designer and developer behind this website, wire animation included."
- There's no footer credit, no "built by" line, and no `generator` or `author` meta tag. Footer: "© 2026 Wire Lion Engineering Club. Student organization at UCCS."
- Tech stack, inferred from the page source and headers: **Next.js** (`/_next/static`, Turbopack chunks, React Server Components payload, `x-nextjs-prerender` header), hosted on **Vercel** (`server: Vercel`, `x-vercel-cache`), font **JetBrains Mono** (self-hosted woff2), installable web-app manifest (theme `#07090D`), Open Graph and Twitter card tags, sitemap.xml and robots.txt. The utility-class names look like Tailwind CSS; that's an inference, since the source never names it.
- Other content credit: the Learn video "How does an Arduino read a button?" is "Created by Matthew Barker".

## YouTube links on the site

- https://www.youtube-nocookie.com/embed/BGYTVnDWbCk?rel=0&modestbranding=1&start=22 (Hollow Hive demo embed; video ID `BGYTVnDWbCk` also appears in the home and projects page data)
- https://www.youtube.com/watch?v=BGYTVnDWbCk&t=22s (in the Hollow Hive tech-doc PDF)

There are no other YouTube links. The Learn video is self-hosted (`/video/arduino-button-pullup-720.mp4`).

## Other pages (brief)

- News: "IEEE Region 5 Directors Spotlight Wire Lion" (Oct 15, 2026). On October 9, 2026, IEEE Region 5 Director Christopher Sanderson visited UCCS; quote: "Students showcased hands-on electronics projects and demonstrated the creativity, technical skills, and innovation that will shape tomorrow's engineering workforce." Kaeden isn't named.
- Join: membership via Mountain Lion Connect; "No experience needed. Bring curiosity; we'll hand you a soldering iron."
- About gallery includes "Members chatting at a table with a small jack-o'-lantern in front of them" (`meeting-2114.webp`). That's a club-meeting photo, not a project photo.

## Images downloaded (`images/`)

All are from https://www.wirelionengineering.com.

| File | Source URL | Shows |
|---|---|---|
| hollow-hive-cover.webp | /projects/hollow-hive/cover.webp | Hollow Hive: 3D-printed pumpkin, two round display eyes, ultrasonic sensor on top |
| hollow-hive-block-diagram.webp | /projects/hollow-hive/block-diagram.webp | Hollow Hive system block diagram |
| hollow-hive-power-diagram.webp | /projects/hollow-hive/power-diagram.webp | Hollow Hive power diagram |
| hu-001c-cover.webp | /projects/hu-001c/cover.webp | HU-001C: completed game machine in clear case |
| hu-001c-display-lit.webp | /projects/hu-001c/display-lit.webp | HU-001C: LED matrix lit during play |
| hu-001c-two-completed.webp | /projects/hu-001c/two-completed.webp | HU-001C: two completed units |
| hu-001c-wiring-overview.webp | /projects/hu-001c/wiring-overview.webp | HU-001C: club wiring overview diagram |
| light-alarm-cover.webp | /projects/light-alarm/cover.webp | Light alarm: completed PCB with battery holder |
| light-alarm-schematic.webp | /projects/light-alarm/schematic.webp | Light alarm: schematic |
| traffic-light-cover.webp | /projects/traffic-light/cover.webp | Traffic light intersection scale model |
| meeting-2108.webp | /photos/meeting/meeting-2108.webp | Members presenting the traffic light intersection model (About gallery) |
| meeting-2114.webp | /photos/meeting/meeting-2114.webp | Club meeting with a small jack-o'-lantern on the table (not Hollow Hive) |
| team-kaeden-wellman.webp | /team/kaeden-wellman.webp | Kaeden's officer portrait (Team page) |

## Pages read

All returned HTTP 200 and are saved in `pages/`:

- https://www.wirelionengineering.com/ → index.html
- /projects → projects.html
- /projects/hollow-hive → projects_hollow-hive.html
- /projects/traffic-light-intersection → projects_traffic-light-intersection.html
- /projects/hu-001c-game-machine → projects_hu-001c-game-machine.html
- /projects/light-activated-alarm → projects_light-activated-alarm.html
- /team → team.html
- /about → about.html
- /news → news.html
- /news/ieee-region-5-directors-visit → news_ieee-region-5-directors-visit.html
- /learn → learn.html
- /join → join.html
- /sitemap.xml, /robots.txt
- /docs/wire-lion-hollow-hive.pdf, /docs/wire-lion-hu-001c-game-machine.pdf, /docs/wire-lion-light-activated-alarm.pdf

Failed: none. (https://wirelionengineering.com/ redirects to the www host. The sitemap lists exactly these pages.)
