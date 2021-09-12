# States #

## Definitions ##

```javascript
{
    value, // current state value ({red: "walk"}).
    context, // current context of this state.
    event, // event object that triggers the transition to this state.
    actions, // an array of available actions.
    activities, // a mapping of activities to True if the activity started or False if stopped.
    history, // the previous state instance ( recursive nesting, nice )
    meta, // static metadata definition on the meta of the state node
    done // Whenether the state indicates a final state
}
```

## Methods ##
    - 