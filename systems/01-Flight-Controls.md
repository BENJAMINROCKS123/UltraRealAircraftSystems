# Flight Control Systems

## Primary Flight Controls

### Elevator / Stabilizer
- Controls pitch axis
- Mechanical, hydraulic, or fly-by-wire depending on aircraft type
- Trimmable horizontal stabilizer on most transport-category aircraft
- Feel systems (q-feel, artificial feel units) to provide force feedback proportional to airspeed

### Ailerons / Roll Spoilers
- Primary roll control
- Often assisted by roll spoilers at higher speeds
- Differential aileron deflection and spoiler scheduling are critical for realistic roll response

### Rudder
- Yaw control
- Rudder limiter systems (especially on fly-by-wire aircraft) restrict deflection at high speeds
- Yaw damper integration is essential for Dutch roll damping

## Secondary Flight Controls

### Flaps and Slats
- High-lift devices
- Detailed scheduling of flap/slat positions vs airspeed and configuration
- Load relief systems that automatically retract surfaces if limits are exceeded

### Spoilers / Speed Brakes
- Ground spoilers, flight spoilers, and speed brakes have different logic
- Automatic deployment on touchdown (wheel spin-up or weight-on-wheels logic)

### Trims
- Pitch, roll, and yaw trim systems
- Autotrim functions on many modern aircraft
- Trim runaway protection and cutoff switches

## Fly-by-Wire Specific Considerations
- Control laws (Normal, Alternate, Direct)
- Envelope protection (alpha floor, bank angle protection, high-speed protection)
- Sidestick vs control column priority logic
