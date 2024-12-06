# dpg_log_{timestamp}.csv
Created in function `createIterationLog` in `commandCallback` called by `/{robot_name}/dpgo_ros_node/command`

Every time when the optimization is executed in `runOnceSynchronous` by `ready` is set to `true`, `log_iterate` is called to log:
- `robot_id`: ID of current robot
- `cluster_id`: Cluster of current robot belongs to
- ` num_active_robots`: Numbers of Active robots(can connect to the cluster)
- `iteration`: numbers of global iteration
- `num_poses`: number of poses of this robot
- `bytes_received`: total bytes received
- `iter_time_sec`: iteration time (sec)
- `total_time_sec`: total elapsed time (sec)
- `rel_change`: relative change of the robots' estimate (max distance in 2 estimate poses, just translation)

