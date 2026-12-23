# Autopilot, Flight Director & Flight Management System

## Autopilot Core Modes

### Lateral Modes
- HDG (Heading Select)
- LNAV / NAV (Lateral Navigation from FMS)
- LOC / LOC BC (Localizer)
- VOR
- Rollout (after landing)

### Vertical Modes
- VS (Vertical Speed)
- FLCH / FLC (Flight Level Change)
- VNAV (Vertical Navigation)
- ALT (Altitude Hold)
- GS (Glideslope)
- TO/GA (Takeoff/Go-Around)

### Speed Modes
- Speed Select (IAS or Mach)
- Autothrottle / Autothrust integration
- Thrust modes (N1, EPR, Thrust Hold, Retard)

## Flight Director
- Provides guidance cues to the pilot even when autopilot is disengaged
- Must match the active autopilot modes exactly

## Flight Management System (FMS)
- Route construction (airways, SIDs, STARs, approaches)
- Performance predictions (fuel, time, altitude capability)
- Cost Index and economy calculations
- Vertical path construction (T/C, T/D, speed/altitude constraints)
- RNP and Required Navigation Performance monitoring

## Mode Logic & Annunciations
- Accurate mode transitions and annunciator behavior are critical for realism
- Dual autopilot and dual FMS synchronization logic
