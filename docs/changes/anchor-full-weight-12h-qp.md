# Anchor full weight, stronger anchor momentum, 12h QP

Change only three constants in strategy/index.js:

- ANCHOR_W: 0.35 -> 1.0 (give the anchor sleeve full weight in the blend)
- ANCHOR_MOM: 0.2 -> 0.35 (stronger momentum tilt inside the anchor book)
- QP_MS: 24h -> 12h (re-solve the joint QP twice as often so targets track fresher drift estimates)

Rationale: the anchor book is the most robust sleeve; under-weighting it dilutes its edge with noisier sleeves. A stronger anchor momentum tilt and a shorter QP refresh interval let the book react faster to drift regime changes while the existing cost-aware no-trade band still limits turnover.
