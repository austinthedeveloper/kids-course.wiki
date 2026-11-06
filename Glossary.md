# Glossary

| Term | Meaning |
| --- | --- |
| **Activity template** | A reviewed, versioned activity: instructions, required gear, clearance, age bands, challenge and duration. Only approved templates can be generated. |
| **ADR** | Architecture decision record, in `docs/decisions/`. |
| **Age band** | A catalog filter chosen by the adult. It never implies what a particular child can do. |
| **Candidate** | A layout the generator proposes. It becomes a result only if the independent validator passes it. |
| **Clearance** | Required free space around a station. It is part of the footprint and is never optimized away. |
| **Course** | A set of placed stations, a route, the settings used, and the seed and versions needed to replay it. |
| **Enabler (`EN-xxx`)** | Technical, fixture, quality or review work that stories depend on. |
| **Epic** | The tracking issue for one milestone; stories are its sub-issues. |
| **Fixture** | A named room, gear set or course used by tests, such as `room-l-narrow-couch`. |
| **Footprint** | The floor area an item occupies (rectangle or circle), in centimetres. |
| **Hard rule** | A constraint that can never be traded away: bounds, collisions, stock, approved templates, route, safety restrictions. |
| **Hazard** | An obstacle type for places children must stay away from, such as stairs or a fireplace. |
| **Inventory** | The gear a household owns, with quantities and measured sizes. |
| **Keep-clear** | An obstacle type for space that must stay open, such as a doorway or walking path. |
| **Lock** | Pinning a station so regeneration leaves it exactly where it is. |
| **No-go zone** | Any blocked region the adult marks; stations and routes must avoid it. |
| **No-solution result** | An honest failure with reason codes and suggestions, instead of a faked layout. |
| **Obstacle** | A furniture, hazard or keep-clear shape inside a room. |
| **Open question (`Q-xx`)** | A product or safety decision only the owner can make. |
| **Pose** | A station's centre point and rotation. |
| **Review gate** | The explicit adult acknowledgement required before the play view. |
| **Route** | The path between stations. It has practical width and never crosses walls or blocked regions. |
| **Seed** | The number that makes generation repeatable. |
| **Soft score** | A preference (variety, short transitions, less rearranging) used only to choose among valid candidates. |
| **Spike (`SP-xxx`)** | A time-boxed investigation that ends in a decision. |
| **Station** | One placed activity: a template, the specific gear assigned to it, a pose and a lock flag. |
| **Unlimited mode** | A room with no boundary. The app suggests a sequence and states that fit was not checked. |
| **User story (`US-xxx`)** | A backlog item describing observable value for a parent, caregiver or maintainer. |
| **Validator** | The independent check of every hard rule, run on every candidate and after every edit. |
| **World coordinates** | Real-world centimetres, top-down, x right and y down. Pixels are only a view of them. |
