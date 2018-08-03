The automatic submission of a large number of jobs proves hazardous once the jobs have to be cancelled for any reason. The Cancel utility program (call via `scancels`) can help speed up this process by cancelling a large number of jobs in one short command.

# Command line Arguments
Usage: `scancels [job_id] [-f n_jobs] [-l n_jobs] [-F]`

### job_id (optional)
Specifies the ID of the job to be cancelled. This forwards SLURM's `scancel`.

### -f, --first (optional)
Usage: -f n_jobs, --first n_jobs
Cancels the first `n_jobs` jobs in queue for the current user sequentially and prints a success message for each job.

### -l, --last (optional)
Cancels the last `N` jobs in queue for the current user sequentially and prints a success message for each job.

### -F, --force (optional)
Usage: -F, --force

Force immediate cancellation in combination with the other options. This is faster than sequential cancellation, but cannot be interrupted.

### -h, --help (optional)
Print help to screen.