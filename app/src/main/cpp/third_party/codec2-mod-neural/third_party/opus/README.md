# FARGAN runtime from Opus

These files are copied from the Opus codec by the Xiph.Org Foundation
(https://github.com/xiph/opus). They are BSD-3-Clause licensed, see COPYING.
The upstream commit is in UPSTREAM_COMMIT. It is the same commit the released
model was trained with.

Only what FARGAN needs is here. Three files are changed on copy so that they
build without the rest of Opus, and two for the speed on ARM:

* dnn/fargan.c - the LPCNet, PLC and pitch headers are not included, dnn/fargan_defs.h is included instead
* dnn/fargan.h - freq.h and pitchdnn.h are replaced by dnn/fargan_defs.h
* dnn/nnet.c - the DRED and PLC model headers are replaced by dnn/fargan_defs.h
* dnn/vec_neon.h - sgemv16x1() and sgemv8x1() read the float weights in sequence, in blocks of 16 or 8 outputs
* dnn/fargan.c - fargan_pack_weights() puts the weights into that order, once, in 3.1 MB of memory

In the order of the model every step of the matrix product is a new cache line.
On a core with a small cache (Cortex-A55) that took five times as long as the
arithmetic. The output is the same bit by bit. sync.sh does not make these two
changes: apply them again after it.

dnn/fargan_defs.h is not part of Opus. It holds the few constants FARGAN takes
from the left out headers, with the same values as upstream.

To update from another Opus tree run

    bash third_party/opus/sync.sh /path/to/opus

and check that the model still matches with tests/compare_with_python.py.
Only update together with a model trained on the same Opus commit.
