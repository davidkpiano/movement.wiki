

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