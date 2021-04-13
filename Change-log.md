[v1.4](../../azure-sql-tips/releases/tag/v1.4)

- Fixed btree indexes with GUID columns tip (1100) to include Full-Text, XML, spatial indexes in object size calculation
- Fixed CCI candidates tip (1290) to not recommend CCI for tables with unsupported data types
- Added a tip (1430) to report on high rate of query compilations
- Fixed tip exclusion to work when multiple tips are produced by the same query in the script

[v1.3](../../azure-sql-tips/releases/tag/v1.3)

- Added a tip (1420) to report on recent notable blocking
- Improved details for btree indexes with GUID columns tip (1100) to include object row count

[v1.2](../../azure-sql-tips/releases/tag/v1.2)

- Changed large PVS tip (1270) to include database used, allocated, and maxsize info in details
- Changed top queries tip (1320) to include replica updateability info in details
- Changed to only produce compression candidates (1180), CCI candidates (1290), paused resumable index ops (1280) tips on primary
- Worked around a bug in sys.dm_resource_governor_workload_groups_history_ex causing negative memory grant/timeout statistics (1160, 1165)

[v1.1](../../azure-sql-tips/releases/tag/v1.1)

- Fixed to evaluate more tips with lower permissions

[v1.0](../../azure-sql-tips/releases/tag/v1.0)

- Initial release
