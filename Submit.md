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
