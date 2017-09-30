The `motor_encoder.msg` has the following structure:

```
Header header
int32 count
int32 count_change
```

Where the header refers to the standard `std_msgs/Header`:

```
#sequence ID: consecutively increasing ID
uint32 seq
#Two-integer timestamp that is expressed as:
# * stamp.secs: seconds (stamp_secs) since epoch
# * stamp.nsecs: nanoseconds since stamp_secs
# time-handling sugar is provided by the client library
time stamp
#Frame this data is associated with
string frame_id
```

The `frame_id` does not seem to be used. 

## Usage (c++)

Include the phidgets msg type:

```
#include "phidgets/motor_encoder.h"
```

Then read messages of the type `phidgets::motor_encoder`.

