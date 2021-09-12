# Hierarchical State Nodes #
- Allow to infinitely nest machines since both machine and states have the same schema.
- Helps to be atomic with each state and expand them to state machines.
- States with child states start with their initial child state machine.
- Events not handle by current state or parent do not trigger transitions.
# Parallel State Nodes #
- State machines with type of parallel have no transitions between it's states.
- For example apps that allow upload and download states have two states with their internal machine.
- Can be use for concurrent processes.
# History State Nodes #
- Tells the macine to go to the last state value of the region.
- Uses `type: "history"`, `history: <shallow, deep>`, `target`. Target is use when no history exist.
- After a history state is reached, it will transition to the previous state that machine was when it was reached ( think of a fan with Pow on and off).
- History can be accesed directly with `.history` on a state.