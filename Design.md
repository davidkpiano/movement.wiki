### Keyframe
```scss
// Simple keyframe
$keyframe: (left: 100px);

// Multiple properties
$keyframe: (left: 100px, color: green);

// Specifying an offset
$keyframe: (left: 100px, color: green, offset: 10%);

// Via m-keyframe() function
$keyframe: m-keyframe((left: 100px, ...), $offset: 0.1);
```

### Keyframes
```scss
// Simple keyframe list (default spacing: distribute)
$keyframes: ((left: 100px), (left: 200px));

// Keyframe list with offsets
$keyframes: ((left: 100px, offset: 0.1), (left: 200px, offset: 0.4));
$keyframes: ((left: 100px, offset: 10%), (left: 200px, offset: 90%));

// Keyframe map (keyed offsets)
$keyframes: (0.1: (left: 100px), 0.4: (left: 200px));
$keyframes: (0%: (left: 0), 15%: (left: 100px), 100%: (left: 200px));

// Via m-keyframes() function
$keyframes: m-keyframes(((left: 100px), (left: 200px)), $spacing: paced(left));
```

### KeyframeEffect
```scss
$elem: &; // or '.foo', any selector, etc.

// Example - simple
$effect: m-keyframe-effect($elem, (left: 100px), 3s);

// Example - specify multiple properties
$effect-a: m-keyframe-effect($elem, (left: 100px, top: 300px), 3s);

// Example - specify multiple keyframes
$effect-b: m-keyframe-effect($elem, ((left: 100px), (left: 300px)), 3s);

.bar.active {
  @include m-play($effect);
}

// Expected CSS output
@keyframes ke-1 {
  to { left: 100px; }
}

@keyframes ke-2 {
  to {
    left: 100px;
    top: 300px;
  }
}

@keyframes ke-3 {
  0% { left: 100px; }
  100% { left: 300px; }
}

.bar.active {
  .foo {
    animation-name: ke-1;
    animation-duration: 3s;
  }
}
```

### GroupEffect
```scss
// Group example:
// ||---a---|     |
// ||-----b------||
// ||--c--|       |
// start ... finish

// Auto timing - determined by child effect with longest duration (e.g. 500ms)
$effect: m-group-effect((
  m-keyframe-effect($elem, (...), 250ms),
  m-keyframe-effect($elem, (...), 500ms)
));

// Explicit duration
$effect: m-group-effect($elem, (...), 350ms);

// Timing options
$effect: m-group-effect($elem, (...), (
  duration: 350ms,
  delay: 50ms,
  easing: ease-in-out
));

.bar.active {
  @include m-play($effect);
}
```

### SequenceEffect
```scss
// Sequence example:
// ||---a---|                  |
// |        |-----b-----|      |
// |                    |--c--||
// start ................ finish

// Auto timing - determined by sum of durations of child effects
$effect: m-sequence-effect((
  m-keyframe-effect($elem, (...), 250ms),
  m-keyframe-effect($elem, (...), 500ms)
));

// Explicit duration
$effect: m-sequence-effect($elem, (...), 350ms);

// Timing options
$effect: m-sequence-effect($elem, (...), (
  duration: 350ms,
  delay: 50ms,
  easing: ease-in-out
));

.bar.active {
  @include m-play($effect);
}
```