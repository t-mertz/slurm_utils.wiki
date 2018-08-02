The automatic submission of a large number of jobs proves hazardous once the jobs have to be cancelled for any reason. The Cancel utility program (call via `scancels`) can help speed up this process by cancelling a large number of jobs in one short command.

# Options

* `[job_id]`:           cancel job_id. This forwards SLURM's `scancel`.
* `[-f N] [--first N]`: cancel the first `N` jobs in queue for the current user sequentially and print status message.
* `[-l N] [--last N]`:  cancel the last `N` jobs in queue for the current user sequentially and print status message.
* `[-F] [--force]`:     Force immediate cancellation for the options above. This is faster than sequential cancellation, but cannot be interrupted.