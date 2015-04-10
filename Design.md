

## KeyframeEffect
```scss
// Example - simple
$effect: m-keyframe-effect($elem, (left: 100px), 3000);

// Example - specify multiple properties
$effect-a: m-keyframe-effect($elem, (left: 100px, top: 300px), 3000);

// Example - specify multiple keyframes
$effect-b: m-keyframe-effect($elem, ((left: 100px), (left: 300px)), 3000);
```