### Keyframe
```scss
// Simple keyframe
$keyframe: (left: 100px);

// Multiple properties
$keyframe: (left: 100px, color: green);

// Specifying an offset
$keyframe: (left: 100px, color: green, offset: 0.1s);
$keyframe: (left: 100px, color: green, offset: 10%);

// Via m-keyframe() function
$keyframe: m-keyframe((left: 100px, ...), $offset: 0.1s);
```

### Keyframe collection
```scss
// Simple keyframe list (pacing inherited from consumer)
$keyframes: ((left: 100px), (left: 200px));

// Keyframe list with offsets
$keyframes: ((left: 100px, offset: 0.1s), (left: 200px, offset: 0.4s));
$keyframes: ((left: 100px, offset: 10%), (left: 200px, offset: 90%));

// Keyframe map (keyed offsets)
$keyframes: (0.1s: (left: 100px), 0.4s: (left: 200px));
$keyframes: (0%: (left: 0), 10%: (left: 100px), 100%: (left: 200px));
```

### KeyframeEffect
```scss
$elem: &; // or '.foo', any selector, etc.

// Example - simple
$effect: m-keyframe-effect($elem, (left: 100px), 3000);

// Example - specify multiple properties
$effect-a: m-keyframe-effect($elem, (left: 100px, top: 300px), 3000);

// Example - specify multiple keyframes
$effect-b: m-keyframe-effect($elem, ((left: 100px), (left: 300px)), 3000);

.bar.active {
  @include m-animate($effect);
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
    animation-duration: 3000ms;
  }
}
```

### GroupEffect
```scss
$effect: m-group-effect((
  m-keyframe-effect($elem, (...), 250),
  m-keyframe-effect($elem, (...), 500)
));

.bar.active {
  @include m-animate($effect);
}
```

### SequenceEffect
```scss
$effect: m-sequence-effect((
  m-keyframe-effect($elem, (...), 250),
  m-keyframe-effect($elem, (...), 500)
));

.bar.active {
  @include m-animate($effect);
}
```