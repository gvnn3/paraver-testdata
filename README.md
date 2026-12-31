# paraver-testdata

Traces and configuration files used by the test suites of
[paraver-kernel](https://github.com/gvnn3/paraver-kernel) and
[wxparaver](https://github.com/gvnn3/wxparaver) (`make check` in each).

The traces (`*.prv`) are stored with [Git LFS](https://git-lfs.com); install it
before cloning, or run `git lfs pull` afterwards.

## Use

Clone next to the two source trees, where both test suites look for it:

```
parent/
  paraver-kernel/
  wxparaver/
  paraver-testdata/
```

or point `PARAVER_TESTDATA` at the clone. Tests that need data are skipped
when it is not found.

## Contents

| Trace | Tasks | Size | Used |
|---|---|---|---|
| `nemo.new_pt2pt.48.6.nopers.1it` | 48 | 31 MB | always |
| `nemo.new_pt2pt.96.6.nopers.1it` | 96 | 64 MB | always |
| `nemo.new_pt2pt.48.6.nopers` | 48 | 197 MB | with `PARAVER_TEST_FULL=1` |

Each trace is three files: `.prv` (records), `.pcf` (labels and colours) and
`.row` (object names).

Configuration files: `cache_MPKI.cfg`, `multispectral_MPI_metrics.cfg`,
`multispectral_scalar_metrics.cfg`, `mutispectral_link2src.cfg`,
`semantic_module.cfg`, `some_prv_views.cfg`.

The test suites refer to these files by name; renaming one means updating
`tests/` in both repositories.

## Origin

Copied unchanged (apart from file permissions) from a local `using_paraver`
directory, which appears to be Paraver training material: MPI traces of the
NEMO ocean model taken in July 2021, with the cfgs used to analyse them. The
licence of the traces and cfgs has not been confirmed, which is why this
repository is private. Confirm it before making the repository public.
