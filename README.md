# vmono-bench-data

Data for vmono-bench, the benchmark in `bench/` of
[vmono](https://github.com/doneill612/vmono). The system that builds, runs and
scores the benchmark lives there; what it is run against lives here.

## What belongs here

- Fixtures: which repositories make up a workspace, each as a URL and a full
  commit hash, with the package text and the hand-written context file.
- Tasks against those fixtures: instructions, checks and reference solutions
  that we wrote.
- Adapters that turn a third-party benchmark into fixtures and tasks.

## What does not belong here

The benchmarked repositories, and content copied from third-party benchmarks:
their prompts, patches and tests. Those are fetched at pinned revisions when
tasks are built.

## Sources

The first third-party source is
[WideSWE](https://github.com/ZJU-ACES-ISE/WideSWE), with its
[data](https://huggingface.co/datasets/wangbaoyi/WideSWE). Its GitHub repository
declares no license and the dataset is marked "other", with upstream licenses
applying. Settle what may be redistributed or published before this repository
or results from it are made public.
