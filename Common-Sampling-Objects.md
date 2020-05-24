## Fixed Vertical Profile

* Examples
  - Fixed atmospheric profiler/sounder
  - Oceanography profiler on moorings (CTD, ADCP)

* Output 1: Profile Shape
  - Can also be provided in SensorML description (i.e. not as output data)
  - Profile base location (lat/lon/alt)
  - Array of bin depths or altitudes
  - Only updated if instrument is moved or number/positions of bins is changed 

* Output 2: Profile Data
  - Array of measured values
  - Updated everytime a new profile is acquired


## Mobile Vertical Profile (sounder on ship or ground vehicle)

* Examples
  - Atmospheric profiler/sounder on vehicle
  - Oceanography profiler on ships (ADCP)

* Output 1: Profile Shape
  - Array of bin depths or altitudes
  - Only updated if number/positions of bins is changed 

* Output 2: Profile Data
  - Profile base location (lat/lon/alt)
  - Array of measured values
  - Updated everytime a new profile is acquired


## Fixed Rotating Profile

* Examples
  - Doppler radar at fixed station (Nexrad)

* Output 1: Profile Shape
  - Timestamp
  - Profile base location (lat/lon/alt)
  - Array of bin radial distances
  - Only updated if equipment is moved or number/positions of bins is changed
  - May change if instrument has several modes 

* Output 2: Profile Data
  - Timestamp
  - Mode ID
  - Profile direction (azimuth/elevation)
  - Array of measured values
