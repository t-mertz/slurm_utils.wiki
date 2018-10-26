Here we describe the syntax and the meaning of the available options in the configuration file.

# Basic structure
A configuration file (usually with a `.ini` file extension) always has the following structure:

    [<section>]
    <option>=<value>
    <option>=<value>

    [<section>]
    <option>=<value>

\<section>, \<option> and \<value> can be replaced by anything.

In general this is just a grouped value assignment, however, there are some important rules:
* Options can only appear in sections
* Only one section name or value assignment is allowed per line
* Assignments may not be spread over multiple lines
* Empty lines and whitespaces are ignored
* Line comments start with `;`

# SUTILS Configuration File
In SUTILS the configuration file has several predefined (general, slurm) and user-defined (parameters) sections.

## Predefined sections
### general section
The general section is created automatically by `sconfig -c` (since v0.3.0) and by `ssubmit -F` (v0.2.0). This is a complete list of possible options:
* jobname
* 

## User sections
Users can create new sections to define parameters following the guide below.

### Scalar parameters
A scalar parameter takes scalar values. The corresponding section looks like:

    [par-<name>]
    value=<value>

It is possible to specify several values for which one would like to do a calculation via:

    [par-<name>]
    values=<value>,<value>,<value>

For convenience there are also shortcuts for creating parameter ranges:

    [par-<name>]
    lo=<smallest value>
    hi=<largest value>
    step=<step size>

This considers values `lo+x*step<=hi`.
It is also possible to specify the number of points (including endpoints) instead, which selects the appropriate step size automatically.

    [par-<name>]
    lo=<smallest value>
    hi=<largest value>
    points=<number of points>

### Vector parameters (not implemented yet)
This will be added in the future.

> Not finished yet!
