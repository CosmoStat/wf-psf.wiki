Welcome to the WaveDiff tutorial!

This tutorial serves as a walk-through guide of how to set up runs of `WaveDiff` with different configuration settings.

# Basic Execution

The `WaveDiff` pipeline is launched and managed by `wf_psf/run.py` script.

A list of command-line arguments can be displayed using the `--help` option:

```
> python wf_psf/run.py --help
usage: run.py [-h] --conffile CONFFILE --repodir REPODIR --outputdir OUTPUTDIR

optional arguments:
  -h, --help            show this help message and exit
  --conffile CONFFILE, -c CONFFILE
                        a configuration file containing program settings.
  --repodir REPODIR, -r REPODIR
                        the path of the code repository directory.
  --outputdir OUTPUTDIR, -o OUTPUTDIR
                        the path of the output directory.
```

There are three arguments, which the user should specify when launching the pipeline.

The first argument: `--confile CONFFILE` specifies the path to the configuration file storing the parameter options for running the pipeline.

The second argument: `--repodir REPODIR` is the path to the `WaveDiff` repository.

The third argument: `--outputdir OUTPUTDIR` is used to set the path to the output directory, which stores the `WaveDiff` results.

To run `WaveDiff`, use the following command:

```
> python wf_psf/run.py -c /path/to/config/file -r /path/to/wf-psf -o /path/to/output/dir
```

# Configuration

