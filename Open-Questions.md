# Open questions

Decisions only the owner can make. Each is an issue: answer it there, update the docs it names, then close it. Work blocked by a question may be built against clearly labelled placeholders but cannot be marked done.

| Question | Needed for | Blocks |
| --- | --- | --- |
| [Q-05 (#19)](https://github.com/austinthedeveloper/kids-course/issues/19): Must the MVP work fully offline after first load? | M0 | [EN-032 (#78)](https://github.com/austinthedeveloper/kids-course/issues/78) |
| [Q-01 (#20)](https://github.com/austinthedeveloper/kids-course/issues/20): Which equipment does the initial household own, in what sizes and quantities? | M1 | [EN-008 (#26)](https://github.com/austinthedeveloper/kids-course/issues/26) |
| [Q-02 (#21)](https://github.com/austinthedeveloper/kids-course/issues/21): Which activity templates are approved for the first catalog, and who reviews them? | M1 | [EN-010 (#28)](https://github.com/austinthedeveloper/kids-course/issues/28), [EN-026 (#72)](https://github.com/austinthedeveloper/kids-course/issues/72) |
| [Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22): Which age bands are supported, and what readiness prompts does the adult see? | M1 | [EN-010 (#28)](https://github.com/austinthedeveloper/kids-course/issues/28), [US-025 (#46)](https://github.com/austinthedeveloper/kids-course/issues/46) |
| [Q-04 (#23)](https://github.com/austinthedeveloper/kids-course/issues/23): What clearance values and minimum route width does the app enforce? | M1 | [EN-010 (#28)](https://github.com/austinthedeveloper/kids-course/issues/28), [EN-019 (#50)](https://github.com/austinthedeveloper/kids-course/issues/50) |
| [Q-09 (#24)](https://github.com/austinthedeveloper/kids-course/issues/24): How does a multi-item station define its footprint (station envelope)? | M1 | [EN-009 (#27)](https://github.com/austinthedeveloper/kids-course/issues/27), [EN-016 (#44)](https://github.com/austinthedeveloper/kids-course/issues/44) |
| [Q-10 (#25)](https://github.com/austinthedeveloper/kids-course/issues/25): Data model gaps: entry/exit points, inventory snapshot on Course, goal vocabulary | M1 | Nothing directly |
| [Q-07 (#42)](https://github.com/austinthedeveloper/kids-course/issues/42): Is course flow one-direction only at launch, or are loops allowed? | M3 | [EN-019 (#50)](https://github.com/austinthedeveloper/kids-course/issues/50) |
| [Q-06 (#57)](https://github.com/austinthedeveloper/kids-course/issues/57): Is print required for the first alpha, and does MVP need a black-and-white mode? | M4 | [US-015 (#65)](https://github.com/austinthedeveloper/kids-course/issues/65) |
| [Q-08 (#58)](https://github.com/austinthedeveloper/kids-course/issues/58): Are setup instructions primarily read on a phone or on a larger screen? | M4 | [US-029 (#67)](https://github.com/austinthedeveloper/kids-course/issues/67) |
| [Q-11 (#89)](https://github.com/austinthedeveloper/kids-course/issues/89): Confirm Azure hosting details: service, subscription, pipeline tool and domain | M5 | [EN-033 (#90)](https://github.com/austinthedeveloper/kids-course/issues/90) |

## Most urgent

- [Q-01 (#20)](https://github.com/austinthedeveloper/kids-course/issues/20), [Q-02 (#21)](https://github.com/austinthedeveloper/kids-course/issues/21), [Q-03 (#22)](https://github.com/austinthedeveloper/kids-course/issues/22), [Q-04 (#23)](https://github.com/austinthedeveloper/kids-course/issues/23) and [Q-09 (#24)](https://github.com/austinthedeveloper/kids-course/issues/24) gate the equipment and activity catalog in M1. Three of them (activities and reviewer, age bands, clearance values) are safety decisions that need informed human review.

[Q-11 (#89)](https://github.com/austinthedeveloper/kids-course/issues/89) gates Azure provisioning, which waits until M5 because development stays local until then.

Two other owner actions aren't questions but do block work: the real-device check ([SP-001 (#17)](https://github.com/austinthedeveloper/kids-course/issues/17)) and the storage decisions ([EN-007 (#18)](https://github.com/austinthedeveloper/kids-course/issues/18)).
