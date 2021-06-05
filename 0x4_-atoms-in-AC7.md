### 0x40: System reverb type

|    |    |
|----|----|
|40 01 _rr_|Reverb type|

### 0x41: System chorus type

|    |    |
|----|----|
|41 01 _cc_|Chorus type|

### 0x42: System delay type

|    |    |
|----|----|
|42 01 _dd_|Delay type|

### 0x46: System reverb individual parameters

|    |    |
|----|----|
|46 02 00 _vv_|Same as 40 01 _vv_|
|46 02 01 _vv_|Reverb time|
|46 02 02 _vv_|_TBD_|
|46 02 03 _vv_|_TBD_|
|46 02 04 _vv_|_TBD_|
|46 02 05 _vv_|Reverb send return|

### 0x47: System chorus parameters

|    |    |
|----|----|
|47 02 00 _vv_|Same as 41 01 _vv_|
|47 02 01 _vv_|LFO Rate|
|47 02 02 _vv_|LFO Depth|
|47 02 03 _vv_|_TBD_|
|47 02 04 _vv_|_TBD_|
|47 02 05 _vv_|_TBD_|
|47 02 06 _vv_|Chorus send to Reverb|
|47 02 07 _vv_|Chorus send to Delay|
|47 02 08 _vv_|Chorus send return|

### 0x48: System delay parameters

|    |    |
|----|----|
|48 02 00 _vv_|Same as 42 01 _vv_|
|48 03 01 _uu_ _vv_|Delay Time (100*_uu_ + _vv_, units of approx. 0.30 milliseconds. Maximum 2972)|
|48 02 02 _vv_|Delay decay rate|
|48 02 03 _vv_|Delay high damp|
|48 02 04 _vv_|Delay L time ratio|
|48 02 05 _vv_|Delay feedback|
|48 02 06 _vv_|Delay R time ratio|
|48 02 07 _vv_|Delay L channel amplitude|
|48 02 08 _vv_|Delay stereo center amplitude|
|48 02 09 _vv_|Delay R channel amplitude|
|48 02 0A _vv_|_TBD_|
|48 02 0B _vv_|Delay send to Reverb|
|48 02 0C _vv_|Delay send return|

### 0x45: System delay parameters (2)

|    |    |
|----|----|
|45 01 _vv_|Same as 48 02 0B _vv_|
