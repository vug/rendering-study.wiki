# Dependencies

[[Dependencies]]
# Transparency Strategies

## Triangle Sorting

* Use alpha blending (`glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);`)
* Render opaques first with both depth testing (`glEnable(GL_DEPTH_TEST);`) and depth buffer writing on.
* Sort each triangle of transparent objects from back-to-front. (`std:sort` by closest vertex distance to camera)
* Render each triangle in a separate draw call (This is why it's slow? I don't have a batching mechanism yet) keeping depth testing on but turning of depth buffer writing (`glDepthMask(GL_FALSE);`)
* See how artifacts can emerge when two triangles have same distance:

[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/00.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/01.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/02.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/03.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/04.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/05.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/06.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/07.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/08.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/09.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/10.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/11.png]]
[[https://github.com/vug/rendering-study/blob/master/screenshots/triangle-sorting-artifact/12.png]]