> **Learning-CAD:** material for self-guided learning about Onshape CAD.

# CAD Track: Onshape first

Back to [Home](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Home) · [Roadmap](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Roadmap) · [Learning Resources](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Learning-Resources) · Related: [Simulation Track](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Simulation-Track)

📖 **Wiki:** [CAD Track in the team wiki](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/CAD-Track) · [Wiki home](https://github.com/Koolaupoko-FTC/Learning-Java/wiki)

## Decision
- **Primary tool: Onshape.** It's browser-based, so there are no slow uploads and it works on any laptop. Several students can edit the same model at once, FIRST community parts libraries are built in, and FIRST teams get it free.
- **Fusion is only a bridge**, used for one job: getting a design into Autodesk Synthesis (see *Getting designs into a simulator* below). One trained student does that step at design-review time. Nobody else needs Fusion day to day.
- Why: the students said Fusion's slow uploads put them off. Onshape avoids that, and gm0 also recommends it for beginners, low-spec computers, and many people sharing one model.

## Team setup (mentor, one time)
- [ ] Set up a free **Onshape Educator Plan** for the team: class, student accounts, shared team folder. Follow Onshape's "Onboarding your FIRST Robotics Team" guide.
- [ ] Add parts libraries: **MKCAD FTC Parts Library** app, **Team 2901's FTC library**, and REV's public Onshape models.
- [ ] Copy in the **BIOBUZZ field model** when it's available.
- [ ] Folder layout: `/Robot-2027/` (master assembly + one doc per subsystem), `/Training/` (one doc per student), `/Library/` (team-made common parts).
- [ ] Naming: `SUBSYSTEM-PartName` (e.g. `DT-SidePlate`, `LIFT-Carriage`).

> 💡 **Onshape has Versions and Branches**, just like Git. Teach them together: "a branch is a safe place to try an idea" works for code and CAD.

## Levels
| Level | Skills | Check-off |
|---|---|---|
| Apprentice | Navigation, sketches, constraints, extrude/revolve/fillet, holes, part studio | Model a REV bracket from its spec sheet (dimensions within 0.1 mm) |
| Contributor | Assemblies, mates and mate connectors, parts libraries, patterns, configurations, drawings | Assemble the current drivetrain from library parts; it moves correctly when animated |
| Owner | Top-down design (master sketch / layout), design for manufacture (3D print, laser cut, REV extrusion), sim-ready assemblies, design reviews | Designs a mechanism, takes it through sim, defends it at design review |

## Units and drills
| Unit | Topic | Drill (🎮 = in Onshape, 🔧 = build/measure) |
|---|---|---|
| C1 | Navigation, documents, tabs | Open a library robot; find 5 named parts; take a section view |
| C2 | Sketching and constraints | Fully constrain (all black) a gusset plate sketch from a drawing |
| C3 | Part features | Model a REV 15 mm extrusion bracket; compare with the real one using calipers 🔧 |
| C4 | Multi-part studios | Model a 3D-printable spacer + bracket pair; export STL and print one 🔧 |
| C5 | Assemblies and mates | Mate a wheel, axle, bearing and motor; animate the revolute mate |
| C6 | Parts libraries and REV extrusion | Build a 2-motor chassis from library parts (see REV tip below) |
| C7 | Configurations and drawings | One spacer part with 5 length configurations; make a shop drawing |
| C8 | Top-down design | Master sketch for a lift: change one dimension and the whole lift updates |
| C9 | Sim-ready modeling | Prep the chassis assembly for export (rules below); hand it to the sim owner |
| C10 | Design review | Present clearance, mass, sim results; decide go/no-go |

**REV tip:** most online FTC Onshape tutorials use goBILDA or Tetrix, and REV extrusions can be awkward to mate. Use **mate connectors** placed on the extrusion's slot centerline or hole pattern. Then make a team "REV extrusion how-to" doc as an Owner-level project. **TBD:** link a good REV-specific video if one turns up.

## Sim-ready modeling rules (teach early)
These make both simulator routes work and are good practice anyway:
1. Keep **one top-level robot assembly**; subsystems are sub-assemblies inside it.
2. **Fix/ground the chassis** (the first instance).
3. Use **revolute** mates for wheels/arms and **slider** mates for lifts. Name mates that should move (e.g. `dof_left_wheel`). Use fastened mates for everything rigid.
4. Assign **materials** (aluminum, polycarbonate, PLA) so mass and center of gravity are realistic.
5. Simplify: no screws or threads in the sim copy. Use a configuration like `Sim` vs `Full`.

## Getting designs into a simulator
| Route | Steps | Who | Good for |
|---|---|---|---|
| **A: Synthesis (easiest to drive)** | Onshape → export assembly as **STEP** → import into Fusion → **re-create joints** (STEP keeps geometry but not mates) → Synthesis Exporter add-in → drive on the field in Synthesis | One trained "sim owner" | Driver practice, comparing designs, reach and cycle time |
| **B: onshape-to-robot (advanced)** | Python tool reads the Onshape assembly through the API → URDF / SDF / MuJoCo → test in PyBullet or MuJoCo, or load into Gazebo / Isaac Sim | Mentor + Owner-level student | Physics questions (tipping, stall, scripted controllers); a bridge to college-level robotics |
| **C: Inside Onshape** | Animate mates for range of motion and interference; mass properties for CG; FEA (Onshape simulation / SimScale) for part strength | Everyone (Contributor+) | Fast checks with no export: "does it fit, does it collide, will it bend?" |

Route B notes: needs Onshape API keys (Developer menu), `pip install onshape-to-robot`, and a `config.json` pointing at the assembly URL. Moving joints are identified by mate-naming conventions (rule 3 above). The tool exports gear relations and joint limits, and MuJoCo export also produces a test scene with a floor.

## Design review checklist (Owner-led, mentor attends)
- [ ] Fits the size limit in every position (animate all mates)
- [ ] Mass and CG reasonable; tip risk with lift extended (route C, then A/B)
- [ ] Sim evidence: cycle time / reach vs the alternative design
- [ ] Manufacturing plan: which parts are printed, cut, or off-the-shelf
- [ ] Decision + reasons recorded for the Engineering Portfolio

**TBD:** first-meeting CAD lesson plan; "REV extrusion how-to" doc; choose the sim owner.
