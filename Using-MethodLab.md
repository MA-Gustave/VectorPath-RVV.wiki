# Using the separately versioned MethodLab

VectorPath RVV is the C++ engine. **VLA MethodLab** contains orchestration, measurement workers, GUI, experiment patterns, benchmarks and archived reports.

```text
workspace/
  vectorpath-rvv/
  vla-methodlab/
```

In MethodLab, run `python tools/attach_vectorpath.py --source ../vectorpath-rvv` to install the engine as a local, Git-ignored `engine/` copy, then run `python tools/verify_release.py`. Do not commit MethodLab's local engine copy to its own repository.

The older integrated Lab's experimental results remain historical evidence, not fresh performance measurements of a new release.
