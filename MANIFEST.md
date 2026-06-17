# CollegeFit baked data

- Baked at: `2026-06-16`
- Artifact: `collegefit-data.sql` (data-only INSERTs; apply `db/schema.sql` first)
- sha256: `b880624fc9e05a2f134876e452e3339e1fa0e8b1bb444c37a9c95609f7123256`

## Row counts

| Table | Rows |
|---|---:|
| colleges | 2919 |
| majors | 0 |
| data_sources | 7 |
| data_snapshots | 7 |
| data_snapshot_sources | 7 |
| score_segments | 1638 |
| college_major_enrollment | 59619 |
| admission_records | 59619 |
| fact_sources | 123795 |

## Upstream sources (sha256 of raw .xls)

| Dataset | Province | Year | Parser | raw sha256 |
|---|---|---:|---|---|
| admission_records | 山东 | 2023 | sd-adm-0.1 | `4a82c4fc34305766` |
| admission_records | 山东 | 2024 | sd-adm-0.1 | `16410853de10dd23` |
| admission_records | 山东 | 2025 | sd-adm-0.1 | `9fdc37c96d3ddcee` |
| national_colleges | 全国 | 2025 | moe-col-0.1 | `242939400ecf49de` |
| score_segments | 山东 | 2023 | sd-seg-0.1 | `74121c4034e5c550` |
| score_segments | 山东 | 2024 | sd-seg-0.1 | `51e84bd57fc9da62` |
| score_segments | 山东 | 2025 | sd-seg-0.1 | `b04759698c8f6022` |
