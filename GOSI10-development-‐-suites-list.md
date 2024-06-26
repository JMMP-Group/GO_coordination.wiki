Here we take a note of the suites used to run the experiments for GOSI10 development. The official releases are in **_bold_**.


| GOSI10 ID | SUITE ID  |  NEMO | bathymetry    | forcing | initial cond. | vert. coord. | COMMENTS                                        |
| --------- | --------  | ------|---------------|---------|---------------|--------------|---------
| **_p0.0_**     | **_u-de063_** | **_4.2.2_** | **_old (GOSI9)_**   | **_COREII_**  |    **_EN4_**        |     **_zps_**      ||
| p0.1      | u-dg836 | 4.2.2 | old (GOSI9)   | JRA55   |    EN4        |     zps      ||
| **_p1.0_**      | **_u-fd531_** | **_4.2.2_** | **_Storkey (2024)_**| **_COREII_**  |    **_EN4_**       |     **_zps_**      ||
| **_p1.1_**      | **_u-fd532_** | **_4.2.2_**| **_Storkey (2024)_**| **_JRA55_**   |   **_EN4_**       |     **_zps_**     | |
| **_p1.2_**     | **_u-dg878_** | **_4.2.2_** | **_Storkey (2024)_**| **_JRA55_**   |  **_WOA13v2_**      |     **_zps_**      | |
| p2.0      | u-dg847 | 4.2.2 | Storkey (2024)| JRA55   |  WOA13v2      |     zps      |  using wrong SSS restoring    | 
| p2.0      | u-dg933 | 4.2.2 | Storkey (2024)| JRA55   | WOA13v2      |     zps      |  same as u-dg847, testing impact of [IWM settings](https://code.metoffice.gov.uk/trac/roses-u/changeset?reponame=&new=289767%40d%2Fg%2F9%2F3%2F3&old=289761%40d%2Fg%2F9%2F3%2F3) | 
| **_p2.0_**     | **_u-dh157_**  | **_4.2.2_** | **_Storkey (2024)_**| **_JRA55_**   |  **_WOA13v2_**      |     **_zps_**    |  **_fixed SSS restoring_** |
| p2.0      | u-dh154  | 4.2.2 | Storkey (2024)| JRA55   |  WOA13v2      |     zps      |  opening the Ice Shelf Cavities (based on u-df157) |
| p2.1      | u-dh179  | 4.2.2 | Storkey (2024)| JRA55   |  WOA13v2      |     zps      |  for NEMO5 comparison: switching topgrpahic meltpond off and setting nn_hls=2|

