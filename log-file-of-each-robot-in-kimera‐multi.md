# dpg_log_{timestamp}.csv
Created in `createIterationLog` in the case of `REQUEST_POSE_GRAPH` in `commandCallback` called by `/{robot_name}/dpgo_ros_node/command`

Every time when the optimization is executed in `runOnceSynchronous` by `ready` is set to `true`, `log_iterate` is called to log:
- `robot_id`: ID of current robot
- `cluster_id`: Cluster of current robot belongs to
- `num_active_robots`: Numbers of Active robots(can connect to the cluster)
- `iteration`: numbers of global iteration
- `num_poses`: number of poses of this robot
- `bytes_received`: total bytes received
- `iter_time_sec`: iteration time (sec)
- `total_time_sec`: total elapsed time (sec)
- `rel_change`: relative change of the robots' estimate (max distance in 2 estimate poses, just translation)

When received `UPDATE_WEIGHT` command, `commandCallback` comes to `UPDATE_WEIGHT` case and calls `log_string` to log `UPDATE_WEIGHT`.
This step aims to update the weight during GNC

When received `TERMINATE` command, `commandCallback` comes to `TERMINATE` case and calls `log_string` to log `TERMINATE`. And the `ofilestream` variable is closed.

# kimera_distributed_poses_{timestamp}.csv
Created in `saveSortedPosesToFile` (`savePosesToFile` originally) in `logTimerCallback`.
Output the timestamps, translation and rotation (quaternion form) of keyframes every 10 seconds if variable `backend_update_count_` > 0.

# kimera_distributed_keyframes.csv
Created in `saveSubmapAtlas` called by `logTimerCallback` to output the poses of all keyframes in their respective submaps every 10 seconds.
- `keyframe_stamp_ns`: timestamp of KF
- `keyframe_id`: ID of KF
- `submap_id`: ID of submaps
- `qx,qy,qz,qw`: rotation
- `tx,ty,tz`: translation

# kimera_distributed_submaps.csv
Created in `saveSubmapAtlas` called by `logTimerCallback` to output the poses of all submaps in the robot's odometry frame every 10 seconds.
- `submap_stamp_ns`: timestamp of submap
- `submap_id`: ID of submap
- `qx,qy,qz,qw`: rotation
- `tx,ty,tz`: translation

# lcd_log.csv
Created in `createdLogFiles` called by `DistributedLoopClosure::initialize` if run online and `config.log_output_` is set true. This file is to log loop closure statistics.

`logLcdStat` is called by `logTimerCallback` every 10 seconds to log:

- `stamp_ns`: Current timestamp in `Kimera-Multi`
- `bow_matches`: The number of Matching BoW
- `mono_verifications`: The number of geometry verification of monocular
- `stereo_verifications`: The number of geometry verification of stereo
- `num_loop_closures`: The number of KF in the loop closure
- `bow_bytes`: Bytes of total received BoWs
- `vlc_bytes`: Bytes of total received VLC frames
- `bow_backlog`: Current backlog (number of missing BoW)
- `vlc_backlog`: Current backlog (number of missing VLC frames)
- `num_loops_with_robots`: The number of loops for all robots

`closeLogFiles` closes this file. (No use)

# loop_closure.csv
Created in `createdLogFiles` called by `DistributedLoopClosure::initialize` if run online and `config.log_output_` is set true. This file is to log inter-robot loop closures.

`logLoopClosure` is called in `DistributedLoopClosure::processLocalPoseGraph`(For intra-robot, called in `localPoseGraphCallback` called by `/{robot_name}/kimera_vio_ros/pose_graph_incremental`) and `DistributedLoopClosure::verifyLoopSpin`(For inter-robot, called in thread with `runVerification` if `queued_lc_` isn't empty) to log:

- `robot1`: ID of robot as source in the loop closure
- `pose1`: KF of robot as source in the loop closure
- `robot2`: ID of robot as destination in the loop closure
- `pose2`: KF of robot as destination in the loop closure
- `qx,qy,qz,qw`: rotation of transformation
- `tx,ty,tz`: translation of transformation
- `norm_bow_score`: Normalized score of BoW
- `mono_inliers`: The number of inliners in monocular
- `stereo_inliers`: The number of inliners in stereo
- `stamp_ns`: time this loop closure is detected

`closeLogFiles` closes this file. (No use)

# odometry_poses.csv
Created in `createdLogFiles` called by `DistributedLoopClosure::initialize` if run online and `config.log_output_` is set true. This file is to log received odometry poses of **keyframes** from VIO.

`logOdometryPose` is called in `processLocalPoseGraph` called in `localPoseGraphCallback` called by `/{robot_name}/kimera_vio_ros/pose_graph_incremental` to log:

- `stamp_ns`: timestamp of received message
- `robot_index`: My ID of robot
- `pose_index`: Pose index of destination in edges
- `qx,qy,qz,qw`: rotation received
- `tx,ty,tz`: translation received

`closeLogFiles` closes this file. (No use)

# measurements.csv
Created in `PGOAgent::reset()` to call `mLogger.logMeasurements` to log relative pose measurements to file (currently only work for 3D data):

- `robot_src`: Index of 1st robot
- `pose_src`: Index of 1st pose
- `robot_dst`: Index of 2nd robot
- `pose_dst`:  Index of 2nd pose
- `qx,qy,qz,qw`: rotation measurement
- `tx,ty,tz`: translation measurement
- `kappa`: Rotational measurement precision
- `tau`: Translational measurement precision 
- `is_known_inlier`: If measurement weight is fixed
- `weight`: Weight between (0,1) used in Graduated Non-Convexity

# trajectory_initial.csv
Created in `PGOAgent::initializeInGlobalFrame` to call `mLogger.logTrajectory` to log trajectory to file (currently only work for 3D data)

- `pose_index`: Index of pose
- `qx,qy,qz,qw`: rotation
- `tx,ty,tz`: translation

# trajectory_optimized.csv
Created in `PGOAgent::reset` to call `mLogger.logTrajectory` to log trajectory to file (currently only work for 3D data)
- `pose_index`: Index of pose
- `qx,qy,qz,qw`: rotation
- `tx,ty,tz`: translation

# X.txt
Created in `PGOAgent::reset` to call `writeMatrixToFile` to log `X` (Internal optimization iterate (before rounding))