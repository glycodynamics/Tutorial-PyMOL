# PyMOL Tutorial

![PyMOL](https://img.shields.io/badge/PyMOL-2.x-1f6feb)
![Level](https://img.shields.io/badge/level-intermediate-8957e5)
![Topic](https://img.shields.io/badge/topic-molecular%20visualization-0f7b6c)

An intermediate tutorial on **PyMOL**, focused on the settings that turn a
screenshot into a publication-quality figure. It covers selections, colouring,
ray tracing, surfaces and a few tricks for imitating the look of other
rendering packages.

Every section is self-contained: paste the commands into the PyMOL command
line and compare your result with the figure shown.

---

## Contents

| | Section | |
| --- | --- | --- |
| | [Before you start](#before-you-start) | Install PyMOL |
| 1 | [The PyMOL interface](#1-the-pymol-interface) | Panels and layout |
| 2 | [Loading structures](#2-loading-structures) | Local files, PDB fetch, biological assemblies |
| 3 | [Viewing and editing modes](#3-viewing-and-editing-modes) | Switching modes, model states |
| 4 | [Mouse controls](#4-mouse-controls) | Button map for both modes |
| 5 | [Aligning structures](#5-aligning-structures) | `align`, `cealign`, `super` |
| 6 | [Selections](#6-selections) | Selection language, operator table, centre of mass |
| 7 | [Colour](#7-colour) | Menu schemes and `util.*` shortcuts |
| 8 | [Rendering with ray](#8-rendering-with-ray) | `ray`, `hash_max`, saving images |
| 9 | [Image settings](#9-image-settings) | Ray trace modes and gain |
| 10 | [Representations](#10-representations) | Sticks, cartoon, secondary structure, surface |
| 11 | [Highlighting properties](#11-highlighting-properties) | Hydrophobic core example |
| 12 | [Slicing through a surface](#12-slicing-through-a-surface) | Reproducible clipping |
| 13 | [Imitating other packages](#13-imitating-other-packages) | QuteMol and Goodsell styles |
| | [Plugins](#plugins) | Plugin manager and APBS |

---

## Before you start

Install one of the following if you do not already have PyMOL:

- **[Open source version](https://pymolwiki.org/index.php/Windows_Install)** — freely available.
- **[Incentive version](https://pymol.org/2/#download)** — licence required (individual, student, teacher or site-wide).

> **Note**
> PyMOL is free for teachers and students. Register for an educational-use
> licence at [pymol.org/edu](https://pymol.org/edu).

---

## 1. The PyMOL interface

![The PyMOL graphical interface](images/Screen%20Shot%202022-03-03%20at%207.40.34%20PM.png)

---

## 2. Loading structures

**From a local file**

`File → Open → browse to a PDB, CIF or MOL2 file → Open`

**From the Protein Data Bank**

`File → Get PDB → enter a PDB ID (for example 3CHB) → Download`

**From the command line**

```
fetch 1qoh                 # loads the asymmetric unit
fetch 1qoh, type=pdb1      # loads the biological assembly
```

---

## 3. Viewing and editing modes

PyMOL has two mouse modes. Switch between them next to **Mouse Mode** in the
bottom-right panel.

| Mode | Use it for |
| --- | --- |
| **Viewing** | Rotating, translating and zooming; changing representations. |
| **Editing** | Rotating bonds, replacing atoms, moving atoms and residues. |

![Viewing and editing modes](images/Image_modes.png)

The bottom row of the interface also holds the drag-window option, state
controls, sequence view, rock camera and full screen.

**Try it**

1. Load a multi-state structure and play through its 15 models:
   ```
   fetch 7LOI
   ```
2. Set **Mouse Mode: Editing** and **Selecting: Atoms**, then select two, three
   and four atoms in turn.

---

## 4. Mouse controls

A three-button mouse makes this far easier than a trackpad or a single-button mouse.

**Viewing mode**

| Action | Result |
| --- | --- |
| Left click | Make a selection |
| Middle click | Centre the camera |
| Middle wheel | Z-plane clipping |
| Right click | Open menu |
| Left drag | Rotate the camera |
| Middle drag | Translate the camera |
| Right drag | Zoom the camera |

**Editing mode**

| Action | Result |
| --- | --- |
| Left click | Make a pick |
| Middle click | Centre the camera |
| Right click | Open menu |

---

## 5. Aligning structures

PyMOL can superpose one structure onto another, or onto every structure in the
object list: `Action → Align → to molecule`.

The command line offers more control. Load two structures and align them:

```
fetch 1qoh, type=pdb1
fetch 2chb
align 1qoh, 2chb
```

Now try the two alternatives and compare all three results:

```
cealign 1qoh, 2chb
super 1qoh, 2chb
```

![Structure alignment in PyMOL](images/Image_align.png)

---

## 6. Selections

Selections can be made three ways:

- Switch the mouse to **Selecting** and click the unit you want.
- Display the sequence and pick residues or a chain from it.
- Use the selection language, which most commands accept as an argument.

```
show spheres, solvent and chain A
```

### Selection operators

| Operator | Alias | Description |
| --- | --- | --- |
| **Generic** | | |
| `all` | `*` | All atoms currently loaded into PyMOL |
| `none` | | Empty selection |
| `model 1qoh` | `m. 1qoh` | All atoms from the object `1qoh` |
| `chain C` | `c. C` | Chain identifier `C` |
| `resn ALA` | `r. ALA` | Residue name `ALA` |
| `resi 100-200` | `i. 100-200` | Residue numbers 100 to 200 |
| **Chemical classes** | | |
| `organic` | `org.` | Non-polymer organic compounds such as ligands and buffers |
| `inorganic` | `ino.` | Non-polymer inorganic atoms and ions |
| `solvent` | `sol.` | Water molecules |
| `polymer` | `pol.` | Protein or nucleic acid |
| `polymer.protein` | | Protein (PyMOL 2.1 and later) |
| `polymer.nucleic` | | Nucleic acid (PyMOL 2.1 and later) |
| `hetatm` | | Atoms loaded from PDB `HETATM` records |
| `hydrogens` | `h.` | Hydrogen atoms |
| `backbone` | `bb.` | Polymer backbone atoms (PyMOL 1.6.1 and later) |
| `sidechain` | `sc.` | Polymer non-backbone atoms (PyMOL 1.6.1 and later) |
| `metals` | | Metal atoms (PyMOL 1.6.1 and later) |
| `donors` | `don.` | Hydrogen-bond donor atoms |
| `acceptors` | `acc.` | Hydrogen-bond acceptor atoms |
| `label "Hello World"` | | Atoms carrying that label (PyMOL 1.9 and later) |

### Centres

Centre of mass of the current selection:

```
centerofmass sele
```

Place a pseudoatom at a given position and show it:

```
pseudoatom com, pos=[-35.972, 42.456, 14.847]
show spheres, com
```

---

## 7. Colour

Load a structure to experiment on:

```
fetch 1qoh, type=pdb1
bg_color white
```

**From the colour menu**

| Scheme | What it does |
| --- | --- |
| By element | Six sets, each with eight or nine colour schemes |
| By chain | Each chain gets a different element scheme |
| By ss | Helix (red/cyan), loop (yellow/purple/red), sheet (green/pink/purple) |
| Spectrum | Rainbow colouring |

**From the command line**

| Command | What it does |
| --- | --- |
| `util.cbax` | Wrapper around *colour atomic*, where `x` is `g`, `b`, `m`, `k`, `o`, `p`, `s`, `w` or `y` |
| `util.cbc` | Colour every chain differently |
| `util.chainbow` | Rainbow colouring along each chain |
| `util.ss` | Legacy secondary-structure assignment. **Do not use.** |

---

## 8. Rendering with ray

Publication-quality images are produced with `ray`. Rendering can take anywhere
from seconds to several minutes depending on scene complexity, image size and
your hardware.

```
ray [ width [, height [, renderer [, angle [, shift ]]]]]
```

`width` and `height` accept any non-negative integer.

- Both zero, or `ray` with no arguments, uses the current window size.
- One value given and the other zero or omitted scales the missing dimension to
  preserve the current aspect ratio.

Set up a scene and render it:

```
reinitialize
fetch 1nqu, type=pdb1
split_states 1nqu
bg_color white
orient
util.cbc
remove ! polymer
ray 1024, 1024
```

### Rendering speed

Rendering speed is governed by `hash_max`. A higher value is faster but uses
more memory, so raise it carefully.

```
get hash_max
set hash_max, 200
ray
```

Measurements on one scene:

| `hash_max` | Memory | Render time | Frames per hour |
| --- | --- | --- | --- |
| 100 | 11 GB | 9.69 s | 371.4 |
| 200 | 12 GB | 4.36 s | 825.3 |
| 400 | 13 GB | 6.28 s | 573.4 |
| 800 | 18 GB | 9.95 s | 361.8 |

### Saving an image

After `ray`, save with:

```
save pymol_image.png
```

Or combine rendering and saving in one step with `png`:

```
png filename [, width [, height [, dpi [, ray [, quiet ]]]]]
```

| Argument | Meaning |
| --- | --- |
| `filename` | Path to write to |
| `width` | Pixels, or inches (`in`) or centimetres (`cm`). With a unit suffix, `dpi` is required. Giving only one of width or height preserves the aspect ratio. Default: current |
| `height` | As for width. Default: current |
| `dpi` | Dots per inch. Default: unspecified |
| `ray` | `0` or `1`: run `ray` first. Default: `0` |

```
png ~/Desktop/pymol_image.png, width=10cm, dpi=300, ray=1
png ~/Desktop/pymol_image.png, width=1200, height=1200, dpi=300, ray=1
```

The first writes a roughly four-inch square image at 300 dpi. Leaving out `dpi`
yields a 1200 x 1200 image at your system's default pixel density. Either way
you skip rescaling the figure afterwards in GIMP or Photoshop.

---

## 9. Image settings

```
reinitialize
fetch 1nqu, async=0
bg_color white
util.cbc
remove ! polymer
set hash_max, 200
select none
```

Inspect the current values:

```
get ray_shadows
get ray_trace_color
get ray_trace_fog
get depth_cue
```

And change them with `set`:

```
set spec_reflect, off
set ray_shadows, off
set ray_trace_color, black
set ray_trace_fog, 0
set ray_opaque_background, on
```

### 9.1 Ray trace modes

```
reinitialize
fetch 1nqu, async=0
bg_color white
util.cbc
remove ! polymer
set ray_trace_mode, 1    # line thickness independent of magnification
```

```
ray                      # good when zoomed in, lines look thick at low magnification
ray 2400, 2400           # line thickness scales with resolution
```

![Comparison of ray trace modes](images/image_ray_trace.png)

### 9.2 Ray trace gain

Line thickness is tuned with `ray_trace_gain`:

```
set ray_trace_gain, 1
set ray_trace_gain, 2
set ray_trace_gain, 0.12
```

![Effect of ray trace gain](images/image_ray_gain.png)

---

## 10. Representations

### 10.1 Sticks

```
set valence, 0
set stick_radius, 1
```

![Stick representation at different radii](images/image_stick_radius.png)

### 10.2 Cartoon

```
as cartoon
cartoon rect
cartoon oval
cartoon tube
cartoon loop
cartoon automatic
cartoon putty
```

![Cartoon representation styles](images/image_cartoon.png)

### 10.3 Cartoon options

```
as cartoon
set cartoon_fancy_helices, 1
set cartoon_flat_sheets, 0
set cartoon_smooth_loops, 1
```

![Fancy helices and smoothed loops](images/image_cartoon_types.png)

### 10.4 Secondary structure

PyMOL's internal secondary-structure assignment is not always right. You can
override it yourself:

```
reinitialize
fetch 1nqu, async=0
bg_color white
orient
util.cbc
remove ! polymer
select c. C & i. 85-109          # check what is being selected first
alter c. C & i. 85-109, ss='L'
as cartoon
```

![Secondary structure reassigned by hand](images/image_set_secondry_str.png)

Colouring by secondary structure makes the figure easier to read:

```
as cartoon
color red, ss h
color blue, ss s
color yellow, ss l+
set cartoon_smooth_loops, 1
set cartoon_flat_sheets, 0
```

![Cartoon coloured by secondary structure](images/image_color_options.png)

### 10.5 Surface

Surfaces can be shown from the menu (`S → surface`) or from the command line:

```
reinitialize
fetch 1nqu, async=0
remove solvent
orient
bg_color white
color red, ss h
color marine, ss s
color yellow, ss l+
as surface
```

**Surface quality** controls how finely the surface is drawn. Low values such
as `0` are rough approximations and are fast, which helps with large surfaces.
For publication figures and a truer representation of the biological surface,
use `2`, `3` or `4`. Typical values are `1` to `3`.

```
get surface_quality
set surface_quality, 2
ray
```

![Surface quality comparison](images/image_surf_quality.png)

**Specular reflection** controls how sharp or diffuse reflections are, which
is the difference between a shiny and a dull surface. It works together with
`spec_power`.

```
get spec_refl
set spec_refl, 1.5
ray
set spec_refl, 5
ray
```

![Specular reflection comparison](images/Image_surf_spec_refl.png)

**Solvent radius** changes how PyMOL interprets surfaces and surface area. The
default is 1.4 A.

```
get solvent_radius
set solvent_radius, 2.0
set surface_solvent, on
```

![Effect of solvent radius](images/image_solvent_radius.png)

---

## 11. Highlighting properties

Show the hydrophobic core of 1nqu. First set up the scene:

```
reinitialize
fetch 1nqu
orient
bg_color white
set hash_max, 400
as cartoon, all
color gray, all
remove solvent
```

Then select the hydrophobic residues and render:

```
select hydrophobes, (r. ala+gly+val+ile+leu+phe+met)
show spheres, (hydrophobes and (!name c+n+o))
color orange, hydrophobes
disable hydrophobes
show surface, polymer
set transparency, 0.5
show sticks, organic
color green, organic
ray 1200
save hydrophobes_low.png
```

![Hydrophobic core shown through a transparent surface](images/image_hydrophobes.png)

> **Warning**
> The following settings are expensive. Only run them on a powerful machine.

```
set spec_power, 200
set spec_refl, 1.5
set surface_quality, 2
set antialias, 2
ray 1200
save hydrophobes_high.png
```

---

## 12. Slicing through a surface

```
reinitialize
fetch 1nqu, async=0
remove solvent
orient
bg_color white
color red, ss h
color marine, ss s
color yellow, ss l+
as surface
```

Turn these off before going further:

```
set depth_cue, 0
set ray_shadows, 0
set ray_trace_mode, 0
```

A molecule can be clipped by scrolling the mouse wheel, but the Python below is
fully reproducible, which matters when you need the same figure twice.

```python
fraction = 0.42
view = cmd.get_view()
near_dist = fraction * (view[16] - view[15])
far_dist = (view[16] - view[15]) - near_dist
cmd.clip("near", -near_dist)
ray
```

Change the interior colour and make the background solid:

```
set ray_interior_color, grey90
set opaque_background
ray
```

Change the surface colour:

```
set surface_color, white
ray
```

Render the foreground separately:

```python
cmd.clip("near", near_dist)
cmd.clip("far", far_dist)
as cartoon
util.cbc
unset opaque_background      # do not skip this
ray
```

The surface and cartoon renders can then be overlaid in PowerPoint or any image
editor.

![Sliced surface with cartoon interior](images/image_surf_slices.png)

---

## 13. Imitating other packages

### 13.1 QuteMol style

QuteMol aims at clarity, making the 3D shape of a large molecule easier to
read. Ball-and-stick, space-fill and licorice are its most common modes. See
[qutemol.sourceforge.net](http://qutemol.sourceforge.net/).

```
reinitialize
fetch 1nqu, async=0
bg_color white
remove solvent
orient
```

```
set_color oxygen, [1.0, 0.4, 0.4]
set_color nitrogen, [0.5, 0.5, 1.0]
as spheres
util.cbaw
bg white
```

```
set light_count, 8
set spec_count, 1
set shininess, 10
set specular, 0.25
set ambient, 0
set direct, 0
set reflect, 1.5
set ray_shadow_decay_factor, 0.1
set ray_shadow_decay_range, 2
```

> **Note**
> Leave `ray_shadow` switched on for this one.

![QuteMol-style rendering](images/image_quietmol.png)

### 13.2 Goodsell style

Prof. David S. Goodsell is known for his watercolour paintings of cell
interiors, such as the Cascade surveillance complex of the type I CRISPR
system from *Escherichia coli* (2015). PyMOL can approximate that look.

```
reinitialize
fetch 1nqu, tmp, async=0
bg_color white
set hash_max, 400

as sticks
set valence, 0
set stick_radius, 1.7

color lightblue, not org
color magenta, org
remove solvent
```

Then set the lighting and ray-tracing options:

```
unset specular
set ray_trace_gain, 0
set ray_trace_mode, 3
bg_color white
set ray_trace_color, black
unset depth_cue
ray
```

![Goodsell-style rendering](images/image_david_goodsell.png)

---

## Plugins

Browse and install plugins from `Plugin → Plugin Manager → Install New Plugin`.

**APBS electrostatics.** The Adaptive Poisson-Boltzmann Solver is a free
macromolecular electrostatics program available inside PyMOL. It displays the
result as an electrostatic potential mapped onto the molecular surface.

`Plugin → APBS Electrostatics`

---

## Acknowledgements

- [PyMOL Wiki](https://pymolwiki.org/index.php/Main_Page)
- [Dr. Ross Wilson's PyMOL tutorials](https://www.rosswilsonlab.org/pymol)

This workshop is supported by an Institutional Development Award (IDeA) from
the National Institute of General Medical Sciences of the US National
Institutes of Health under award number **P20GM130460**.

---

## Author

**Sushil Mishra, PhD**
Assistant Professor of Biomedical Engineering
Biomolecular Simulation Group, The University of Mississippi
University, MS 38677, USA

[Group website](https://glycodynamics.github.io) ·
[X / @glycodynamics](https://x.com/glycodynamics) ·
[GlyCORE](https://x.com/UM_glycore) ·
[CCBRC](https://pharmacy.olemiss.edu/glycore/computationalchemistrybioinformaticscore)
