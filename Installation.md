# Installation

There are two ways to install SUTILS, either from source or from wheel (a type of Python archive with a .whl file extension). You can download both [here](https://github.com/t-mertz/slurm_utils/releases).

Since this package does not contain any compiled C extensions, the only difference is that with wheel you don't need to extract an archive.

## Installation from Wheel
Download the wheel and install via
`pip install --user <wheel name>`.

The `--user` option is important, since in most cases you won't have write access to `/usr/local/lib/`.

Make sure that you add `~/.local/bin` to your `PATH` environment variable if not already present, so that your terminal can find the executables.

## Installation from Source
Clone the most recent release or download the source and extract via `tar -xf <archive_name>`.

For the actual installation simply type
`pip install --user <path_to_slurm_utils>`.

The `--user` option is important, since in most cases you won't have write access to `/usr/local/lib/`.

Make sure that you add `~/.local/bin` to your `PATH` environment variable if not already present, so that your terminal can find the executables.