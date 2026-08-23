This repository provides a Python implementation of the four-stage encryption
pipeline described in the paper (Algorithm 1 / Algorithm 2, Eqs. 1–9):
Key derivation (Eq. 2) — SHA-256 over `image || master_key` seeds seven
logistic-map parameters used by every later stage.
Puzzle decomposition & dynamic permutation (Eq. 7) — the image is cut
into `b × b` pieces, relocated according to a chaotic ordering, and each
piece is independently rotated/mirrored using a second chaotic sequence.
Dynamic S-box construction (Eq. 8) — a bijective 256-entry
substitution box is built from a third chaotic sequence.
Nonlinear diffusion (Eq. 9) — pixels are substituted through the
S-box and chained with a chaotic keystream so that each cipher pixel
depends on all preceding plaintext pixels.
Decryption exactly inverts each stage given the master key and the
key-derivation hash produced at encryption time.
