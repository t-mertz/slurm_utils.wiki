On this page we go through all features of the _submit_ program.

# Introduction
The terminal command `ssubmit` executes the submission program, which allows you to conveniently submit a large number of SLURM jobs for different parameters. Results will be stored in automatically created subdirectories named after the parameter values used in each calculation.

### Example:
Assuming a calculation is defined by two (varying) parameters A (10 values) and B (4 values), the directory structure would look like this:

    calculation/
     |
     +-- A0_B0/
     |    |
     |    +-- output files
     |
     +-- A0_B1/
     |    |
     |    +-- output files
     |
     +-- A0_B2/
     |    |
     |    +-- output files
     |
     .
     .
     .
     +-- A10_B4/
     |    |
     |    +-- output files
     |
     +-- config.ini
     |
     +-- slurm.log


# Command line options

Usage: `ssubmit [START] N [-f FILENAME] [-F FILENAME] [-h]`

### N
Number of jobs to submit.

### START (optional)
Specifies the index of the first job to submit.
Jobs from `START` to `START+N-1` are submitted.

### -f (optional)
Usage: [-f FILENAME]

Default: FILENAME=config.ini

Specifies the file containing the configuration options.

### -F (optional)
Usage: [-F FILENAME]

Create a default configuration file at `./FILENAME`.

### -h (optional)
Usage: [-h]

Print help to screen.

# Logfile
A logfile containing all job submission information and error data is stored in `./slurm.log`. This is the same output that is also printed to the screen.

After submitting all jobs _ssubmit_ summarizes a summary and displays the next job in line to be submitted.