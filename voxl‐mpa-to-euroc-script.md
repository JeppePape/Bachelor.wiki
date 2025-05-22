The script voxl-mpa_to_euroc.py. Converts px4 drone logs into the euroc MAV format. The script expects a folder containing a tracking and imu_apps folder. The data from the drone should be collected with `voxl-logger --preset_odometry`.

[voxl-mpa_to_euroc](https://github.com/JeppePape/Bachelor/blob/main/DataConversionScripts/voxl-mpa_to_euroc.py)

To run the script: `voxl-mpa_to_euroc.py /path/to/your/data/my_sequence_01`

voxl-mpa log format:
```
<sequence_name>/
  tracking/
    00000.png, 00001.png, 00002.png ...
    data.csv [i, timestamp(ns), gain, exposure(ns), format, height, width, frame_id, reserved]
  imu_apps/
    data.csv [i, timestamp(ns), batch_id, AX(m/s2), AY(m/s2), AZ(m/s2), GX(rad/s), GY(rad/s), GZ(rad/s), T(C)]
```

EuRoC MAV format:
```
<sequence_name>/
  mav0/
    cam0/
      data.csv [#timestamp[ns], filename]
      data/
        *timestamp*.png ...
    imu0/
      data.csv [#timestamp[ns], w_RS_S_x[rad s^-1], w_RS_S_y[rad s^-1], w_RS_S_z[rad s^-1], a_RS_S_x[m s^-2], a_RS_S_y[m s^-2], a_RS_S_z[m s^-2]]
```

Tested running on python 3.12.3