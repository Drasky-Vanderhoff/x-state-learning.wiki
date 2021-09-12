```javascript
Machine({
    id: // identify it and set base string for node state Ids
    initial: // initial state
    states: // child states
        [state-name]: { // individual state
            on: { // transitions
                [action-name]: {

                }
            }
            type: // {"final", "parallel", "history", "compound", "atomic"}
        }
})
```