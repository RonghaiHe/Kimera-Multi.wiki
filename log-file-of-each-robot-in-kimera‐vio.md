# output_lcd_*.csv
## `output_lcd_status.csv`
Initialized in construction function: `LoopClosureDetectorLogger`, then in function `logDebugInfo` called by `LoopClosureDetector::spinOnce` if `logger_` is set to true, it logs **loop closure status** result:

- `#timestamp_kf`: timestamps of KF, i.e. query KF
- `lcd_status`: status of loop closure detection:
  - `LOOP_DETECTED`: Having detected the loop closure, obtained in `verifyAndRecoverPose`;
  - Except the above status, any other status shows **fail** in loop closure detection. Besides, the lower status doesn't satisfy the upper status.
  - `NO_MATCHES`: Query no matching BoW vector in database, obtained in `detectLoop`;
  - `LOW_NSS_FACTOR`: Variable `nss_factor` < `lcd_params_.min_nss_factor` if `lcs_params_.use_nss_`, obtained in `detectLoop`;
  - `LOW_SCORE`: No `query_result` after removing values < `lcd_params_.alpha_ * nss_factor`, obtained in `detectLoop`;
  - `NO_GROUPS`: No `islands` after `lcd_tp_wrapper_->computeIslands`, i.e. without a group of matches with close frame_ids, obtained in `detectLoop`;
  - `FAILED_TEMPORAL_CONSTRAINT`: Hasn't passed the temporal constraint by `lcd_tp_wrapper_->checkTemporalConstraint`, obtained in `detectLoop`;
  - `FAILED_GEOM_VERIFICATION`: Hasn't passed the geometry verification by `geometricVerificationCam2d2d`, obtained in `verifyAndRecoverPose`;
  - `FAILED_POSE_RECOVERY`: Hasn't obtain the valid relative pose by `recoverPoseBody`, obtained in `verifyAndRecoverPose`.
- `query_id`: ID of KF for query, from 0 to the latest one.
- `match_id`: ID of KF for match. Only valid for status `FAILED_*` or `LOOP_DETECTED`.
- `mono_input_size`: Input size of mono verification.
- `mono_inliers`: The number of inlier after mono verification.
- `mono_iters`: RANSAC iteration for mono verification, now is constantly 0.
- `stereo_input_size`: Input size of stereo verification.
- `stereoo_inliers`: The number of inlier after stereo verification.
- `stereo_iters`: RANSAC iteration for stereo verification, now is constantly 1.
- `pgo_size`: Size of RPGO (`pgo_->total_`)
- `pgo_lc_count`: Size of loop closures (`pgo_->total_lc_`)
- `pgo_lc_inliers`: Size of inlier loop closures after **PCM** (`pgo_->total_good_lc_`), now is constantly 1.

## 

## `output_lcd_result.csv`
Initialized in construction function: `LoopClosureDetectorLogger`, then in function `logLoopclosure` called by `logLCDResult` call by `logDebugInfo` (if `logger_` is set to true) called by `LoopClosureDetector::spinOnce`, it logs **loop closure result** :
- `#timestamp_kf`: Timestamps of loop closure (maybe
- `timestamp_query`: Timestamps of query KF.
- `timestamp_match`: Timestamps of match KF.
- `isLoop`: 1 for loop closure while 0 for not.
- `matchKfId`: ID of match KF.
- `queryKfId`: ID of query KF.
- `x,y,z,qw,qx,qy,qz`: Relative pose from match to query

# trajectory
`TUM` format: `x y z qx qy qz qw`
## `traj_pgo.csv`
Initialized in construction function: `LoopClosureDetectorLogger`, then in function `logOptimizedTraj` called by `logLCDResult` call by `logDebugInfo` (if `logger_` is set to true) called by `LoopClosureDetector::spinOnce`, it logs **trajectory after PGO** :

- `#timestamp_kf`: Timestamps of KF
- `x,y,z,qw,qx,qy,qz`: Poses

## `traj_vio.csv`
Initialized in construction function: `BackendLogger`,  then in function `logBackendResultsCSV` called by `logBackendOutput` call by `VioBackend::spinOnce` (if `logger_` is set to true), it logs **trajectory after backend optimization** :

- `#timestamp`: Timestamp of states
- `x,y,z,qw,qx,qy,qz`: Poses
- `vx,vy,vz`： velocity
- `bgx,bgy,bgz,bax,bay,baz`: Bias of IMU
