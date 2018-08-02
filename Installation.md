# Installation

There are two ways to install sutils.

## From Wheel
Download the wheel and install via
`pip install --user sutils*.whl`

## From Source
Clone the most recent release and install via
`pip install --user <path_to_slurm_utils>`

The `--user` option is important, since in most cases you won't have write access for `/usr/local/lib/`.

Make sure that you add `~/.local/bin` to your `PATH` environment variable if not already present, so that your terminal can find the executables.