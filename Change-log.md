# Change log

[v1.2](../../azure-sql-tips/releases/tag/v1.2)

- Changed large PVS tip (1270) to include database used, allocated, and maxsize info in details
- Changed top queries tip (1320) to include replica updateability info in details
- Changed to only produce compression candidates (1180), CCI candidates (1290), paused resumable index ops (1280) tips on primary
- Worked around a bug in sys.dm_resource_governor_workload_groups_history_ex causing negative memory grant/timeout statistics (1160, 1165)

[v1.1](../../azure-sql-tips/releases/tag/v1.1)

- Fixed to evaluate more tips with lower permissions

[v1.0](../../azure-sql-tips/releases/tag/v1.0)

- Initial release
