# Diagrams

Every diagram in the root `README.md` and in `docs/` is a `.d2` file in this
directory. Regenerate the SVGs after editing a
source file:

```sh
d2 architecture.d2 architecture.svg
d2 deploy.d2 deploy.svg
D2_LAYOUT=tala d2 --theme 200 processing.d2 processing.svg
python3 smooth.py processing.svg down
D2_LAYOUT=tala d2 --theme 200 workflow-steps.d2 workflow-steps.svg
python3 smooth.py workflow-steps.svg right --bend 0.1
for f in deletion audio-job; do
  D2_LAYOUT=tala d2 --theme 200 $f.d2 $f.svg
  python3 smooth.py $f.svg down
done
for f in upload step-lifecycle; do
  D2_LAYOUT=dagre d2 --dagre-nodesep 120 --theme 200 $f.d2 $f.svg
  python3 smooth.py $f.svg down
done
```

`architecture.d2` and `deploy.d2` are component diagrams. They set the ELK
layout and theme 200 in their own `d2-config`, so they render with plain
`d2` and need no TALA license or post-processing. Tiers are dashed groups,
and edges are colored by kind: blue for synchronous calls, dashed purple for
asynchronous messaging and automated GitOps syncs, red for data stores, and
grey for image pulls.

Every TALA diagram places every node by hand with `top`/`left` so the layout
stays balanced and the main path sits on one straight line. `smooth.py`
redraws every edge as a straight line between box sides and bends it only when
it would touch another box or a parallel edge. `--bend 0.15` arcs diagonal
edges, bowing up toward a higher target and down toward a lower one. `--fan`
starts every edge leaving the same side of a node from that side's center.

Theme 200 is Dark Mauve, rendered as a single fixed-theme SVG (no
`prefers-color-scheme` variant, so it looks the same regardless of the
viewer's OS/browser theme).

The diagrams use tech-logo icons from `icons/` (sourced from
[Simple Icons](https://simpleicons.org/), recolored to each brand's color, except Kafka and GitHub, which use a light
grey because their black reads poorly on the dark theme
and bundled inline by `d2` at render time — no network access needed to
view the SVG). Reference an icon with a path relative to this directory,
e.g. `icon: icons/go.svg`.
