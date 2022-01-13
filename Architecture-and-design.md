## High-level overview

Basically, nothing complex for now:

![high level architecture](./assets/high-level-architecture.png "High level architecture")

| Component     | Responsibility                                                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Component     | Handle life-cycle and generate virtual nodes                                                                                     |
| Virtual DOM   | Current DOM's state in JS. Actual DOM may be different                                                                           |
| Reconciler    | Compare current state of `Virtual DOM` with new state and decide what should be changed. Update Virtual DOM and schedule changes |
| Changes queue | Store a sequence of changes that should be done to a DOM                                                                         |
| Scheduler     | Reads queue and schedule actual rendering                                                                                        |
| Renderer      | Render changes                                                                                                                   |

## Component

TBD: describe how component should work
