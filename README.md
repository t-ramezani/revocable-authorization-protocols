# Revocable authorization in asynchronous protocols

Research artifact for *Revocable authorization in asynchronous protocols. Which grants remain relevant after a denial?* by Toktam Ramezanifarkhani.

[Download the reproducibility archive](Revocable_authorization_artifact.zip?raw=true) · [SHA-256 checksum](SHA256SUMS)

The archive contains the Lean 4 formalization, ABS worker, Java support code, Python experiments, recorded inputs, computed tables and verification reports. The internal README maps the results in the paper to the files that reproduce them.

## Reproduce the results

Extract the ZIP, keep its directory structure and run these commands in the directory containing the extracted README. Use Python 3.11 with assertions enabled and Lean 4.12.0 on your PATH. The offline experiments use the Python standard library.

```sh
python -B artifact/replay_all.py
python -B artifact/verify_lean.py --report output/Lean_rerun.txt
```

The first command checks 25 regenerated CSV files against the recorded results and preserves six input files. The second builds 73 Lean modules and reports the dependencies of 563 named results. Compare the output with `output/Lean_audit.txt`.

## Where to start

| Question | Files inside the archive |
| --- | --- |
| When does a least sufficient subset exist? | `artifact/DENIALS.md`, `artifact/Answers.lean` |
| Which omissions stay safe when withdrawal options change? | `artifact/Branch.lean`, `artifact/Chain.lean`, `artifact/Gain.lean` |
| How does compilation preserve authorization decisions? | `artifact/TRANSLATION.md`, `artifact/Handlers.lean` |
| Where are the bounds in Theorem 23 proved? | `artifact/Nested.lean`, `artifact/GateExpose.lean`, `artifact/TwoKeys.lean` |
| How were the worker and checkout results obtained? | `artifact/handles.abs`, `artifact/handles.py`, `artifact/CHECKOUT.md`, `artifact/skippable.py` |

## Optional source and runtime checks

To check the checkout source, obtain the [pinned ABS benchmark](https://github.com/abstools/absexamples/blob/eeadc0fd4feb4e7b79478a24701c4ebb311c99c1/collaboratory/examples/Misc/fullTradingSystem.abs) and follow the instructions in the extracted README. Live execution also needs a JDK and the [ABS toolchain](https://github.com/abstools/abstools/releases/tag/v1.11.2). The archive excludes the original benchmark and compiler.

The Lean proofs cover the semantics and assumptions specified in the paper. The recorded Java executions provide experimental evidence. The archive documents the scope of the checks, including timeouts and reproduction limits.

The checksum in this repository covers the ZIP. The separate `SHA256SUMS` inside the ZIP covers its contents. The formalization, experiments and documentation were developed with generative AI assistance.

