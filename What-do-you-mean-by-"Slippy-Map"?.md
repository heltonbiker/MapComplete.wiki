Maps are the most known example of a zoomable interface. Think Google Maps.
In order to make the zoomable behaviour computationally possible, maps are represented as a "Slippy Map", which is a Widget containing small images - tiles - in a grid. For every zoom level, only a quite small subset of images should be loaded and a smaller one should be displayed (it is important to preload tiles around the edges of the current viewport, so that dragging the Slippy Map around will always be displaying something, refreshing the loaded tiles concurrently as you go.

(under construction)