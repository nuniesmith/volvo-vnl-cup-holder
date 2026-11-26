# AGENTS.md — volvo-vnl-cup-holder

A 3D-printed clone of the stock Volvo VNL dash cup holder (**Volvo 84752175 REV P02**) for the ribbed dash shelf, enlarged to fit a **YETI Rambler 36 oz** (3.75 in / 95.3 mm) that the stock holder can't take. Printed on an Ender-3 Neo (220 × 220 × 250 mm), in two parts like the original — main body and spring-loaded clip — plus springs.

## Shared context

Read the shared agent context first: `soul.md` and `memory.md` (especially §8) in the [agents repo](https://github.com/nuniesmith/agents).

## Standing state

- Work proceeds as versioned checkpoints in `src/stl/vX.Y/`: **v0.1** bottle rings and step gauge; **v0.2** mount test pieces (snap posts for the ledge holes) is the current checkpoint. No cup holder body or clip is modelled yet — test pieces first, always.
- Springs: the clip's compression spring comes from the ordered 304 stainless kit (**0.5 × 6 × 25 mm**, ~2–4× softer than stock). The stock part also has a **torsion spring on a metal pin** inside the box loading the tongue — the clone needs that too, or a printed flex tongue instead. That choice is still open.
- Holders clip onto any notch of the ribbed shelf and four fit side by side — preserve that geometry; it's the point of the clone.
- Nothing prints without Jordan's word for that print (standing rule, 2026-11-17).
- Fit is specific to the 2022 VNL 860 cab; Jordan has a new Volvo coming at some point — flag it before a big redesign.
