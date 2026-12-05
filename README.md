# Cymbidium
Cymbidium (commonly known as boat orchids), is a genus of evergreen flowering plants in the orchid family Orchidaceae. Orchids in this genus are epiphytic, lithophytic, terrestrial or rarely leafless saprophytic herbs usually with pseudobulbs. There are usually between three and twelve leaves arranged in two ranks on each pseudobulb or shoot and lasting for several years. From one to a large number of flowers are arranged on an unbranched flowering stem arising from the base of the pseudobulb. The sepals and petals are all free from and similar to each other. The labellum is significantly different from the other petals and the sepals and has three lobes. There are about fifty-five species and sixteen further natural hybrids occurring in the wild from tropical and subtropical Asia to Australia. (source: Wikipedia)

## About this Project
This is an interactive, generative portrait of a cymbidium, drawn entirely from glowing points and fine lines in WebGL. Instead of modeling the flower with meshes or textures, the code builds it from the same parts a botanist would point out, and each one maps to something in the source:
<table>
  <tr>
    <td>In the real plant</td>
    <td>In the code</td>
  </tr>
  <tr>
    <td>One unbranched flowering stem with many flowers</td>
    <td>A single spike with <code>FLOWERS</code> open blooms and <code>BUDS</code> buds</td>
  </tr>
  <tr>
    <td>Sepals and petals that look alike</td>
    <td>Five similar tepals per flower, defined in <code>TEPALS</code></td>
  </tr>
  <tr>
    <td>A labellum that differs from the rest and has three lobes</td>
    <td>The lip, shaped by <code>LIP</code>, <code>CURL</code> and <code>SPOT_MIN</code>/<code>SPOT_MAX</code></td>
  </tr>
  <tr>
    <td>Leaves arranged in two ranks</td>
    <td>A fan of leaves in <code>LEAF_SPECS</code>, plus arching grass in <code>GRASS_SPECS</code></td>
  </tr>
</table>


### Controls
<table>
  <tr>
    <td>Input</td>
    <td>Action</td>
  </tr>
  <tr>
    <td>Mouse move</td>
    <td>Rotate the plant</td>
  </tr>
  <tr>
    <td>Scroll wheel</td>
    <td>Zoom in and out (0.5x to 3x)</td>
  </tr>
  <tr>
    <td>Space</td>
    <td>Pause or resume the animation</td>
  </tr>
  <tr>
    <td>R</td>
    <td>Regenerate the plant with a new random seed</td>
  </tr>
  <tr>
    <td>F</td>
    <td>Toggle flower close-up</td>
  </tr>
  <tr>
    <td>C</td>
    <td>Toggle the calla lilies</td>
  </tr>
  <tr>
    <td>V</td>
    <td>Toggle the vase</td>
  </tr>
</table>

### How it works
+ Point-based rendering. Every petal, leaf, and stem is sampled into thousands of colored points drawn as round discs with `gl.POINTS`.
+ Hairs and web links. Fine hair lines and faint connecting lines between nearby points add texture and give the surfaces their "point-line" look.
+ Procedural geometry. Tepals, the lip (labellum), the column, leaves, grass, and calla lilies are all generated from small parameter tables and cubic Bezier curves. There are no meshes or imported models.
+ Seeded randomness. A small linear congruential generator makes each plant reproducible. Pressing R picks a new seed.
+ Vertex shader animation. Slow sway, fast flutter, surface shimmer, and a gentle whole-plant lean are all computed on the GPU, with grass swaying the most.
+ Custom projection. Mouse-driven rotation and a simple perspective transform are done in the vertex shader, with a depth bias so hairs sit correctly over the surface.

### Customizing
All the main parameters are constants at the top of the `<script>` block:
<table>
  <tr>
    <td>Group</td>
    <td>Constants</td>
    <td>What they change</td>
  </tr>
  <tr>
    <td>Spike</td>
    <td>
      <code>FLOWERS</code>, 
      <code>BUDS</code>, 
      <code>FSIZE</code>, 
      <code>PED</code>, 
      <code>STEMD</code>
    </td>
    <td>Number of flowers and buds, flower size, stalk and stem thickness</td>
  </tr>
  <tr>
    <td>Tepals</td>
    <td>
      <code>WIDTH</code>,
      <code>TIP</code>, 
      <code>VEIN</code>
    </td>
    <td>Petal width, tip shape, vein strength</td>
  </tr>
  <tr>
    <td>Lip and column</td>
    <td>
      <code>LIP</code>,
      <code>CURL</code>,
      <code>CAP</code>,
      <code>SPOT_MIN</code>,
      <code>SPOT_MAX</code>
    </td>
    <td>Lip size and curl, column cap, number of lip spots</td>
  </tr>
  <tr>
    <td>Foliage</td>
    <td>
      <code>NLEAF</code>,
      <code>NGRASS</code>,
      <code>LEAFW</code>,
      <code>CALLA</code>
    </td>
    <td>Leaf and grass counts, leaf width, calla size</td>
  </tr>
  <tr>
    <td>Rendering</td>
    <td>
      <code>DENS</code>,
      <code>WEB</code>,
      <code>WOBBLE</code>,
      <code>PAD</code>
    </td>
    <td>Point density, link amount, sway strength, framing padding</td>
  </tr>
  <tr>
    <td>Palette</td>
    <td>
      <code>COLORS</code>
    </td>
    <td>Every color used, as <code>[r, g, b]</code> values from 0 to 1</td>
  </tr>
</table>

Leaf, grass, and tepal layouts are defined in `LEAF_SPECS`, `GRASS_SPECS`, and `TEPALS`.
