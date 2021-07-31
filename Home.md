# Transparency Strategies

## Triangle Sorting

* Use alpha blending (`glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);`)
* Render opaques first with both depth testing (`glEnable(GL_DEPTH_TEST);`) and depth buffer writing on.
* Sort each triangle of transparent objects from back-to-front. (`std:sort` by closest vertex distance to camera)
* Render each triangle in a separate draw call (This is why it's slow? I don't have a batching mechanism yet) keeping depth testing on but turning of depth buffer writing (`glDepthMask(GL_FALSE);`)
* See how artifacts can emerge when two triangles have same distance: