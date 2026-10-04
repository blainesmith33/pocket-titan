# Pocket Titan Creature Template Standard v0.1

**Project:** Pocket Titan  
**Document Type:** Canonical Architecture Standard  
**Status:** Approved  
**Version:** 0.1

---

# 1. Purpose

The Pocket Titan Creature Template Standard defines the common structural rules used to create, modify, equip, pose, validate, and export creatures within Pocket Titan.

The purpose of this standard is to ensure that creature bodies, equipment, poses, accessories, and generated assets can interact predictably across a reusable miniature-generation system.

Pocket Titan must support creatures with significantly different:

- heights
- body proportions
- head shapes
- limb proportions
- anatomical structures
- equipment sizes
- poses
- printable scales

The system must therefore avoid assuming that all creatures are scaled versions of a single humanoid body.

A dwarf, human, goblin, ogre, dragonborn, quadruped, or other creature may require different anatomical rules even when they share similar equipment concepts.

The Creature Template Standard provides the abstraction layer that makes those differences manageable.

---

# 2. Core Design Principle

Pocket Titan uses **anatomy-aware modular construction**.

Assets are not assumed to fit a creature simply because they belong to the same general category.

Instead:

> The creature template defines the anatomical environment into which compatible assets must fit.

Examples:

- A helmet must conform to the target creature's head dimensions and anatomical features.
- Boots must conform to the target creature's feet and leg structure.
- Armor must respect torso proportions and limb articulation.
- Weapons must align correctly with hands and grip points.
- Back-mounted equipment must avoid wings, tails, horns, and other anatomy where applicable.

The creature template is therefore the authoritative source for anatomical compatibility.

---

# 3. Creature Template

Every Pocket Titan creature begins with a **Creature Template**.

A Creature Template defines the structural properties required to construct a compatible character.

Each template should contain at minimum:

- creature family
- canonical scale
- anatomical type
- skeleton
- body measurements
- attachment sockets
- clearance zones
- morph parameters
- equipment compatibility rules
- pose compatibility
- printability requirements

Example:

```yaml
template_id: humanoid_standard_001
name: Standard Humanoid
version: 0.1

anatomy:
  type: biped_humanoid

reference:
  height_mm: 32

skeleton:
  profile: humanoid_standard_v1

equipment:
  head_profile: humanoid_head_v1
  torso_profile: humanoid_torso_v1
  hand_profile: humanoid_hand_v1
  foot_profile: humanoid_foot_v1
```

---

# 4. Creature Families

Creature Templates may be grouped into broader **Creature Families**.

Creature Families allow related creatures to share assets, skeleton definitions, poses, and fitting logic where appropriate.

Initial conceptual families may include:

```text
Humanoid
Large Humanoid
Small Humanoid
Digitigrade Humanoid
Quadruped
Avian
Serpentine
Multi-Limbed
Construct
Custom / Nonstandard
```

These families are organizational and technical compatibility groups, not fantasy species definitions.

For example:

```text
Human
Elf
Dwarf
Goblin
Orc
```

may all initially belong to a broader humanoid family while still having separate anatomical profiles.

Creature species should not be forced into a shared template when their anatomy requires meaningful differences.

---

# 5. Canonical Scale

Each Creature Template must define a canonical reference scale.

For humanoid tabletop miniatures, Pocket Titan may initially use a reference height such as:

```text
32 mm
```

However, scale must remain configurable.

Pocket Titan should eventually support:

```text
28 mm tabletop
32 mm tabletop
35 mm heroic
54 mm display
75 mm display
100 mm display
custom scale
```

Scaling a character must not simply multiply all geometry without considering printability.

Small-scale output may require:

- thicker weapons
- enlarged hands
- deeper facial features
- reinforced ankles
- simplified ornamentation
- thicker cloth
- stronger attachment points

Therefore:

> Physical output scale and visual proportions are related but distinct parameters.

---

# 6. Coordinate System

Pocket Titan must define a consistent coordinate system for all assets.

Initial convention:

```text
Z = vertical
Y = front/back
X = left/right
```

Positive Z represents upward direction.

The canonical creature origin should be located at or near the center of the creature's base contact plane.

All templates and modular assets must conform to the same coordinate convention.

---

# 7. Skeleton Standard

Rigged creatures must define a named skeletal structure.

For a standard humanoid, the initial skeleton may include:

```text
root
pelvis

spine_01
spine_02
spine_03

neck
head

clavicle_L
upper_arm_L
forearm_L
hand_L

clavicle_R
upper_arm_R
forearm_R
hand_R

thigh_L
calf_L
foot_L
toe_L

thigh_R
calf_R
foot_R
toe_R
```

Optional bones may include:

```text
jaw
eye_L
eye_R

finger bones
thumb bones

tail segments
wing bones
horn controls
ear controls
accessory bones
```

Not every creature must share the same skeleton.

Instead, skeletons must have identifiers such as:

```text
humanoid_standard_v1
digitigrade_humanoid_v1
quadruped_standard_v1
```

Assets and poses may declare which skeleton profiles they support.

---

# 8. Anatomical Measurements

Each Creature Template must expose standardized anatomical measurements.

These measurements allow equipment and accessories to adapt to differently proportioned creatures.

For the head, measurements may include:

```text
head_width
head_depth
head_height

brow_width
brow_height

eye_line_height
eye_spacing

jaw_width

ear_position
ear_projection

neck_radius
neck_height
```

For the torso:

```text
shoulder_width
chest_width
chest_depth
waist_width
waist_depth
torso_height
```

For limbs:

```text
upper_arm_length
upper_arm_radius

forearm_length
forearm_radius

hand_length
hand_width

thigh_length
thigh_radius

calf_length
calf_radius

foot_length
foot_width
```

Measurements should be stored in real dimensions or normalized ratios relative to the creature template's canonical scale.

---

# 9. Anatomical Landmarks

Some equipment requires more than simple dimensions.

Templates should therefore define anatomical landmarks.

Examples:

```text
eye_center_L
eye_center_R

ear_root_L
ear_root_R

horn_root_L
horn_root_R

mouth_center
jaw_tip

shoulder_L
shoulder_R

wrist_L
wrist_R

hip_L
hip_R

ankle_L
ankle_R
```

These landmarks provide spatial references for fitting algorithms.

---

# 10. Attachment Sockets

Creatures may expose standardized attachment sockets.

Initial socket categories may include:

```text
head
head_top
face
neck

chest
back
waist

shoulder_L
shoulder_R

hand_L
hand_R

wrist_L
wrist_R

hip_L
hip_R

foot_L
foot_R

base
```

Creature-specific sockets may also exist.

Examples:

```text
horn_L
horn_R
tail
tail_tip
wing_L
wing_R
saddle
```

Sockets define where an asset attaches but do not guarantee that the asset physically fits.

Compatibility must also be checked against anatomical measurements and clearance zones.

---

# 11. Clearance Zones

Creature Templates should define geometry regions that equipment must respect.

Examples include:

```text
face_clearance
eye_clearance
ear_clearance
horn_clearance
jaw_clearance

shoulder_clearance
arm_swing_clearance

tail_clearance
wing_clearance
```

A helmet may attach correctly to the head socket while still colliding with horns.

Therefore:

> Socket compatibility and geometry compatibility must be evaluated separately.

---

# 12. Morph Parameters

Creature Templates may expose controlled morph parameters.

Examples:

```text
height
body_mass
musculature

shoulder_width
torso_length
arm_length
leg_length

head_size
head_width
head_depth

hand_size
foot_size
```

Morphs must operate within validated ranges.

Example:

```yaml
head_width:
  default: 1.0
  minimum: 0.82
  maximum: 1.25
```

Values outside validated ranges should either:

1. be rejected, or
2. require a different Creature Template.

Extreme anatomy should not be achieved by uncontrolled deformation of an incompatible template.

---

# 13. Equipment Compatibility Classes

Pocket Titan equipment should use one of three primary fitting classes.

## 13.1 Scalable

Assets whose shape can generally scale without major deformation.

Examples:

- shields
- simple jewelry
- some weapons
- simple belts
- certain accessories

---

## 13.2 Morphable

Assets that require controlled deformation to fit the creature.

Examples:

- helmets
- armor
- gloves
- boots
- fitted clothing

Morphable assets must define allowable deformation ranges.

---

## 13.3 Anatomy-Specific

Assets requiring anatomy-specific geometry.

Examples:

- horned-creature helmets
- digitigrade boots
- quadruped armor
- wing harnesses
- unusual skull coverings
- tail armor

These assets must explicitly declare compatible Creature Templates or anatomical profiles.

---

# 14. Equipment Fit Profiles

Assets that attach directly to anatomy should define a fit profile.

Example:

```yaml
asset_id: helmet_kettle_001

type: helmet
fit_class: morphable
socket: head

reference_profile:
  head_width: 1.0
  head_depth: 1.0
  head_height: 1.0

allowed_morph:
  width:
    min: 0.80
    max: 1.30

  depth:
    min: 0.85
    max: 1.20

  height:
    min: 0.90
    max: 1.20

clearance_required:
  - face
  - eyes
  - ears
```

If the target creature falls outside the asset's supported deformation range, Pocket Titan should mark the asset incompatible rather than silently producing poor geometry.

---

# 15. Equipment Fitting

Equipment fitting should conceptually occur in stages.

```text
1. Identify target creature template
2. Identify equipment attachment socket
3. Compare anatomy profile
4. Determine allowed fit transformation
5. Apply scale
6. Apply controlled deformation
7. Align anatomical landmarks
8. Check clearance zones
9. Check mesh intersections
10. Check printability
11. Accept or reject fit
```

This pipeline should remain deterministic wherever possible.

---

# 16. Creature Variants

Creature variants may inherit from another template.

Example:

```text
humanoid_standard
    ├── human
    ├── elf
    ├── dwarf
    ├── goblin
    └── orc
```

Inheritance may allow shared:

- skeletons
- pose libraries
- attachment sockets
- equipment families
- fitting rules

while overriding:

- dimensions
- body proportions
- anatomical landmarks
- morph ranges
- clearance zones

---

# 17. Pose Standard

Poses should reference compatible skeleton profiles.

A pose asset should define:

```yaml
pose_id: humanoid_guard_001

skeleton_profile:
  - humanoid_standard_v1

pose_type: combat

requirements:
  hands: 2
  legs: 2
```

Pose compatibility must account for equipment.

For example:

- a shield may collide with the torso
- a sword may intersect a leg
- large armor may restrict arm positioning
- wings may conflict with weapon placement

Pose validation should therefore occur after character assembly.

---

# 18. Grip Points

Weapons and held objects should define grip points.

Examples:

```text
primary_grip
secondary_grip
trigger_grip
support_grip
```

A two-handed weapon may require both:

```text
primary_grip
secondary_grip
```

The character pose system should align hand sockets with these grip points.

---

# 19. Base Contact

Every printable character must ultimately establish stable contact with its base or support geometry.

Pocket Titan should track:

```text
foot contact points
support contact points
base attachment regions
```

Possible supports may include:

```text
feet
tail
weapon
scenery
cape
environmental prop
```

A character may visually appear to stand correctly while containing only a tiny printable connection.

Pocket Titan should therefore validate both visual contact and structural contact.

---

# 20. Printability Constraints

Creature Templates and assets should support printability metadata.

Potential constraints include:

```text
minimum wall thickness
minimum feature thickness
minimum connection thickness
minimum unsupported projection thickness

minimum ankle thickness
minimum wrist thickness
minimum weapon shaft thickness
minimum base attachment area
```

These constraints may vary based on output scale.

Future profiles may distinguish between:

```text
resin printing
FDM printing
high-detail resin
large-format display printing
```

---

# 21. Geometry Validation

Before export, Pocket Titan should validate assembled geometry.

Validation should eventually include:

```text
non-manifold geometry
open meshes
self-intersections
asset/body intersections
floating geometry
inverted normals
zero-thickness surfaces
unconnected components
insufficient structural connections
```

Not every intersection is invalid.

For example, clothing intentionally overlaps the body.

The validation system must therefore distinguish between:

```text
intentional overlap
allowed penetration
invalid collision
```

---

# 22. Asset Metadata

Every reusable Pocket Titan asset should carry structured metadata.

Minimum conceptual metadata:

```yaml
asset_id:
name:
version:

asset_type:
fit_class:

compatible_templates:
compatible_anatomy:
compatible_skeletons:

attachment_socket:

reference_scale:

morph_limits:

clearance_requirements:

minimum_print_scale:

creator:
license:

validation_status:
```

This metadata should eventually be validated against a formal schema.

---

# 23. Asset Versioning

Assets must be versioned independently from Creature Templates.

Example:

```text
helmet_kettle_001 v1.0
helmet_kettle_001 v1.1
```

Changes to geometry, fitting behavior, metadata, or compatibility may require a new asset version.

Pocket Titan should avoid silently replacing validated assets in ways that break existing character definitions.

---

# 24. Character Specification

A completed Pocket Titan character should be reproducible from a structured Character Specification.

Example:

```yaml
character:
  template: humanoid_dwarf_001

body:
  height: 0.92
  mass: 1.20
  musculature: 1.10

head:
  preset: dwarf_head_003
  width: 1.08

equipment:
  head:
    asset: helmet_kettle_001

  right_hand:
    asset: warhammer_002

pose:
  asset: humanoid_guard_001

base:
  asset: ruined_stone_001

output:
  scale_mm: 32
```

The same specification should generate substantially the same model when processed with the same compatible asset versions.

---

# 25. AI Boundary

AI may assist in creating Character Specifications.

Example input:

```text
Create a short, heavily built goblin warrior with a battered helmet,
a large cleaver, and an aggressive forward stance.
```

The AI layer may translate this request into structured values.

However:

> AI does not override Creature Template constraints.

The deterministic generation system remains responsible for:

- compatibility
- equipment fitting
- geometry assembly
- pose application
- validation
- printability
- export

If the AI requests an incompatible combination, the system should reject or substitute that combination according to explicit rules.

---

# 26. Generated Assets

Future Pocket Titan versions may allow AI-assisted creation of new assets.

Generated assets must still enter the normal asset pipeline.

An AI-generated helmet, for example, must be:

```text
classified
scaled
given attachment metadata
assigned a fit class
tested against compatible templates
validated geometrically
validated for printability
versioned
```

AI-generated geometry must not bypass Pocket Titan standards.

---

# 27. Template Compatibility

Compatibility should be explicit.

Example:

```yaml
compatible_templates:
  - human_standard_001
  - elf_standard_001
  - dwarf_standard_001
```

or:

```yaml
compatible_anatomy:
  - humanoid_head_v1
```

Compatibility should not be inferred solely from asset names.

---

# 28. Failure Behavior

When an asset cannot safely or visually fit a target creature, Pocket Titan should fail clearly.

Example:

```text
Helmet incompatible.

Reason:
Target head depth exceeds validated morph range.

Target:
1.34

Maximum supported:
1.20
```

The system should prefer explicit incompatibility over silently generating distorted geometry.

---

# 29. Extensibility

The Creature Template Standard must support future anatomical types without requiring fundamental redesign.

Future creatures may include:

```text
centaurs
dragons
insects
spiders
slimes
constructs
multi-headed creatures
multi-armed creatures
winged humanoids
serpentine creatures
amorphous creatures
```

The system should therefore avoid assumptions such as:

```text
every creature has two arms
every creature has two legs
every creature has one head
every creature wears humanoid equipment
```

Capabilities should instead be declared explicitly by each template.

---

# 30. Creature Capabilities

Templates should eventually expose capabilities such as:

```yaml
capabilities:
  heads: 1
  arms: 2
  legs: 2

  can_wear_helmet: true
  can_wear_torso_armor: true
  can_hold_weapons: true
  can_use_humanoid_poses: true
```

More complex creatures may expose additional capabilities.

---

# 31. Pocket Titan v0.1 Reference Scope

The first implementation should deliberately remain narrow.

Pocket Titan v0.1 should focus on:

```text
Anatomy:
Biped humanoid

Skeleton:
One humanoid skeleton

Creature variants:
Human-like
Dwarf-like
Goblin-like

Equipment:
One helmet family
One or more weapons

Poses:
Small reference pose library

Base:
One configurable base family

Output:
Printable STL
```

The primary technical proof should be:

> A single helmet design can be fitted appropriately to three significantly different humanoid head proportions while preserving recognizable design, avoiding invalid collisions, and remaining printable.

---

# 32. v0.1 Success Criteria

The Creature Template Standard will be considered successfully demonstrated when Pocket Titan can:

1. Load a humanoid creature template.
2. Apply different validated body proportions.
3. Generate at least three visibly distinct humanoid body profiles.
4. Attach the same morphable helmet design to each profile.
5. Correctly resize and deform that helmet.
6. Preserve required face and eye clearances.
7. Apply at least one compatible pose.
8. Attach at least one held weapon.
9. Place the character on a printable base.
10. Detect obvious invalid intersections.
11. Produce a unified printable model.
12. Export the completed figure as STL.

---

# 33. Governing Principles

Pocket Titan development should preserve the following principles.

### Anatomy is authoritative

Equipment adapts to creatures, not the reverse.

### Compatibility is explicit

Assets must declare where and how they can be used.

### Deformation is bounded

Assets should only morph within validated ranges.

### Reuse is preferred

Reusable templates and assets are preferable to one-off generated geometry.

### Deterministic construction is preferred

Given the same compatible specification and asset versions, Pocket Titan should reproduce the same character.

### AI assists; standards govern

AI may propose designs and configurations but does not bypass compatibility, geometry, or printability rules.

### Printability is a first-class requirement

Pocket Titan creates physical objects, not merely visually convincing 3D renders.

### Failure should be explicit

An incompatible combination should produce a clear failure or substitution path rather than silently creating defective geometry.

---

# 34. Open Questions for Later Standards

The following are intentionally not finalized by this document:

- exact humanoid reference dimensions
- exact default miniature scale
- Blender implementation details
- exact bone orientation conventions
- exact socket transform format
- exact JSON/YAML schema
- resin versus FDM validation profiles
- automatic support generation
- facial generation architecture
- procedural clothing system
- procedural armor generation
- AI model selection
- browser/editor architecture
- commercial licensing model
- community asset format
- texture/color printing support

These should be resolved through separate design decisions and standards rather than embedded prematurely into the Creature Template Standard.

---

# 35. Status

This document establishes the initial conceptual architecture for Pocket Titan creature templates.

Approved by the project owner, this document is the canonical starting standard for implementation:

```text
docs/standards/POCKET_TITAN_CREATURE_TEMPLATE_STANDARD_V0.1.md
```

Future revisions should preserve version history and explicitly document incompatible changes.
