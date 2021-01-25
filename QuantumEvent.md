# QuantumEvent

An instantaneous event that might have happened and moved a quantum mechanical system from one state to another state.

``` swift
public final class QuantumEvent<State: Hashable>
```

## Nested Type Aliases

### `` `Self` ``

``` swift
public typealias `Self` = QuantumEvent<State>
```

## Initializers

### `init(arrivingAt:following:)`

Creates an event that might have happened.

``` swift
public init(arrivingAt arrivalState: State, following immediatelyPrecedingEvent: Self? = nil)
```

#### Parameters

  - arrivalState: The state the event moves the system to.
  - immediatelyPrecedingEvent: The event that this event follows right after.

## Properties

### `state`

The state the event (might have) moved the system to.

``` swift
let state: State
```

If the event is observed to have happened, then the system is known to be in this state at the end of the event, until the next event.

### `initialObservedEvent`

The event that is observed to have started the system at an initial state.

``` swift
var initialObservedEvent: Self
```

When there is only one observed event, `initialObservedEvent === initialObservedEvent`.

> 

### `immediatelyPrecedingObservedEvent`

The observed event that this event follows right after.

``` swift
var immediatelyPrecedingObservedEvent: Self?
```

`nil` is returned for the initial observed event and unobserved events other than those immediately following right after the final observed events.

### `immediatelySucceedingObservedEvent`

The observed event that follows right after this event.

``` swift
var immediatelySucceedingObservedEvent: Self?
```

`nil` is returned for the final observed events and all unobserved events.

### `finalObservedEvent`

The final observed event.

``` swift
var finalObservedEvent: Self
```

When there is only one observed event, `initialObservedEvent === initialObservedEvent`.

> 

### `immediatelyPrecedingUnobservedEvent`

The unobserved event that this event follows right after.

``` swift
var immediatelyPrecedingUnobservedEvent: Self? = nil
```

`nil` is returned for all observed events and unobserved events that immediately follow right after the final observed events.

### `immediatelySucceedingUnobservedEvents`

The unobserved events that follows right after this event.

``` swift
var immediatelySucceedingUnobservedEvents: [Self] = []
```

An empty array is returned for all non-final observed events and all final unobserved events.

### `isObservedEvent`

A `Boolean` value indicating whether the event is observed to have happened.

``` swift
var isObservedEvent: Bool
```

### `isUnobservedEvent`

A `Boolean` value indicating whether the event is yet to have been observed to have happened.

``` swift
var isUnobservedEvent: Bool
```

### `isInitialObservedEvent`

A `Boolean` value indicating whether the event is observed to have started the system at an initial state.

``` swift
var isInitialObservedEvent: Bool
```

> 

### `isFinalObservedEvent`

A `Boolean` value indicating whether the event is the final observed event.

``` swift
var isFinalObservedEvent: Bool
```

> 

### `isFinalUnobservedEvent`

A `Boolean` value indicating whether the event is an unobserved event without other unobserved events following right after it.

``` swift
var isFinalUnobservedEvent: Bool
```

### `isBranchableEvent`

A `Boolean` value indicating whether the event can have unobserved events following right after it.

``` swift
var isBranchableEvent: Bool
```

### `precedingObservedEvents`

The chain of observed events from the initial observed event through the immediately preceding observed events.

``` swift
var precedingObservedEvents: [Self]
```

An empty array is returned for the initial observed event and all unobserved events except fo those following right after the final observed event.

> 

### `succeedingObservedEvents`

The chain of observed events from the immediately succeeding observed events through the final observed event.

``` swift
var succeedingObservedEvents: [Self]
```

An empty array is returned for the final observed event and all unobserved events.

> 

### `precedingUnobservedEvents`

The chain of unobserved events leading to this event.

``` swift
var precedingUnobservedEvents: [Self]
```

An empty array is returned for all observed events and unobserved events that follow right after the final observed event.

> 

### `succeedingUnobservedEvents`

All unobserved events that require this event to be observed if any of them is to be observed.

``` swift
var succeedingUnobservedEvents: [Self]
```

An empty array is returned for all final unobserved events.

> 

### `allUnobservedEvents`

All unobserved events.

``` swift
var allUnobservedEvents: [Self]
```

> 

### `allBranchableEvents`

The final event and all unobserved events.

``` swift
var allBranchableEvents: [Self]
```

> 

### `equiStatalObservedEvents`

All observed events that move the system to the same state as this event does.

``` swift
var equiStatalObservedEvents: [Self]
```

> 

### `equiStatalBranchableEvents`

All branchable events that move the system to the same state as this event does.

``` swift
var equiStatalBranchableEvents: [Self]
```

> 

### `equiStatalUnobservedEvents`

All unobserved events that move the system to the same state as this event does.

``` swift
var equiStatalUnobservedEvents: [Self]
```

> 

### `outcomeProbabilities`

The probability distribution for the outcomes of measuring the system at its present state, if this event is assumed to have happened.

``` swift
var outcomeProbabilities: [State: Double]
```

> 

## Methods

### `move(to:withEquiStatalBranchableEvents:)`

Branches off this event (and optionally its equi-statal events) with new and distinct events that move the system to the given state.

``` swift
public func move(to nextState: State, withEquiStatalBranchableEvents: Bool = false)
```

> 

#### Parameters

  - nextState: The state the new events are to move the system to.
  - withEquiStatalBranchableEvents: A `Boolean` value indicating whether this event's equi-statal events should be branched off with new events.

### `moveSucceedingUnobservedEvents(to:withThisEvent:)`

Branches off all succeeding unobserved events (and optionally this event) with new and distinct events that move the system to the given state.

``` swift
public func moveSucceedingUnobservedEvents(to nextState: State, withThisEvent: Bool = false)
```

> 

#### Parameters

  - nextState: The state the new events are to move the system to.
  - withThisEvent: A `Boolean` value indicating whether this event should be branched off with new events.

### `observeNextEvent()`

Observe which of the events that follows right after this event actually happened.

``` swift
public func observeNextEvent()
```

It is possible that none of the events have happened.

> 
