# Events on 3-D models
#### Background
A cursor is a raycaster which casts a ray directly in front of it. When this array intersects with objects, events such as `click`, `mouseover`, `raycaster-intersected`, etc. should generated.

#### Problem
For some reason these were firing on primitive shaped but weren't firing on a 3-D model, and I didn't know why.

#### Solution
It turns out that, [as the documentation says](https://aframe.io/docs/0.7.0/components/raycaster.html#refreshing-the-target-entities-of-the-raycaster), the raycaster keeps a list of objects to check for intersections with, and this isn't refreshed regularly for performance reasons. Because the 3-D model takes a little time to load, it appears after the raycaster has generated it's initial list.

What's needed is to call `refreshObjects()` on the raycaster when the model has finished loading. This can be done by listening for the `model-loaded` event on the 3-D object, as follows:
```js
var d = document.querySelector('#my-3d-object');
d.addEventListener('model-loaded', function() {
    var r = document.querySelector('a-cursor');
    r.components.raycaster.refreshObjects();
});
```