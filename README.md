# 24 GHz mmWave Radar + WiFi Absorption Sensing, Rendered in Passthrough Mixed Reality

A self-contained sensor pod on the front of a Meta Quest finds people and renders them in passthrough at their real tracked positions, including through a drywall wall, with movement trails and distance labels.

## The problem

People behind walls are invisible to cameras and to the wearer. First responders, search and rescue teams, and caregivers all work in spaces where knowing that a person is in the next room, and where, changes what they do next. Through-wall human sensing exists in research laboratories. It runs on software radios and antenna arrays that cost hundreds to thousands of dollars and fill a bench.

This project brings that capability to a headset pod built from commodity parts.

## How it works

The pod combines two sensing channels that cover each other's weaknesses.

**Direct radar channel.** An HLK-LD2450 24 GHz mmWave radar reports the position, distance, angle, and speed of up to three moving people, ten times per second, out to about 6 meters, across a 120 degree forward field. Radar positions are precise, so this channel renders a sharp, solid figure for each tracked person. A paired LD2410C presence sensor holds a track when a person stops moving, which the tracking radar alone can lose.

**Through-wall channel: WiFi Reflective Absorption Capture.** The pod transmits 2.4 GHz WiFi from a dedicated ESP32. Part of the signal reflects off the near wall and identifies it. Part passes through, reflects off the far wall of the next room, and returns. A human in that room absorbs part of the signal on both passes, so the far wall's return weakens and varies in a pattern tied to the human. The human is detected by the shadow they cast on the far wall's return, not by their own reflection, and the walls themselves supply the reference. A second ESP32 captures channel state information (CSI) per packet, and the headset watches the deeper multipath components for attenuation and change. This channel reports presence, motion, and coarse range through the wall, and renders as a diffuse figure with an uncertainty halo, distinct from a direct radar track.

**Fusion.** Each person carries one of three track states. A direct track is held by the radar and renders sharp. An absorption track is reported only by the WiFi channel and renders diffuse. A held track is a person the presence sensor still confirms at a matching distance after the radar drops them, rendered at their last position and marked stationary.

## Rendering

The application is built in Unity with the Meta XR SDK, with passthrough on. No camera image processing is used: the sensors supply the positions, which avoids camera pipeline cost and keeps the system honest about what it senses.

Radar coordinates are converted through the headset pose at the frame timestamp into world space, so markers stay world-locked when the wearer turns. A Kalman filter per track estimates world position and velocity, and the headset's own motion is subtracted, so detection works while the wearer walks. Static reflectors are mapped during an initial scan and suppressed, so furniture is not reported as people. Height is not measured, so each person renders as a floor-to-1.8 meter capsule on the floor plane, with depth testing off so a person behind a wall still draws over passthrough. Each figure carries a floor trail, a distance label, and a speed readout.

## Hardware

| Part | Role |
|---|---|
| Meta Quest 3S | Display, passthrough, headset pose, application processing |
| HLK-LD2450 | 24 GHz radar, position tracking for up to 3 moving people |
| HLK-LD2410C | Presence sensing, still-person hold |
| ESP32-S3 (main) | Reads both radars, captures WiFi CSI, streams to the headset |
| ESP32 (transmitter) | Dedicated WiFi transmitter for the absorption channel, fixed channel, directional patch antenna |
| 940 nm IR flood array | Feeds the headset tracking cameras in darkness so world-locking holds |
| LiPo battery | Pod power |
| 3D printed mount | Front-center clip, keeps both headset sensor clusters clear, plastic only in front of the antennas |

Total pod target weight is under 100 grams.

## Self-contained by design

The system is headset and pod only. There are no room nodes, no fixed transmitters, no router or venue WiFi, no cloud service, and no phone. The pod runs its own access point and streams to the headset over UDP. It works in any room, outdoors, or on a stage with zero setup, because the walls in front of the wearer are the reference for the through-wall channel.

Natural head motion is used as a synthetic aperture for the WiFi channel: CSI collected across head positions forms a larger virtual antenna array than the pod physically carries, so wearer motion adds signal to that channel instead of only adding noise.

## Honest limits

- The radar tracks up to three moving people at a time, to about 6 meters, inside a 120 degree forward wedge.
- A person standing perfectly still can drop from the radar. The presence sensor holds the track, but it reports distance bands, not a position.
- Drywall, wood, and plastic pass the signals with loss. Brick, concrete, and metal block or reflect them.
- WiFi at 20 to 40 MHz bandwidth gives raw range resolution of meters, not centimeters. The through-wall channel therefore works on relative change in the multipath profile, phase, and super-resolution, and its output is presence, motion, and coarse range. It is a detection channel, not a position sensor, and it is rendered that way.
- While the wearer moves, static objects appear as moving targets to the radar and can occupy its target slots. World-space filtering and the static clutter map reduce this. They do not eliminate it. The reliable operating mode is walking pace with slow head turns.

## Prior art

Through-wall WiFi and radio sensing was established by the MIT CSAIL group: Wi-Vi (2013) tracked moving people through a wall with software radios, WiTrack (2014) moved to a wideband custom radio for precise position, and RF-Capture and RF-Pose (2015 to 2018) reconstructed figures and poses through walls with large antenna arrays and GPU processing. That work commercialized as Emerald, for elder fall detection.

The contribution here is the combination: a reflective absorption variant that uses the wall returns as the reference instead of cancelling them, run on an ESP32 in a self-contained headset pod, fused with mmWave radar for position, with head motion as a synthetic aperture. The research systems proved the physics on laboratory hardware. This project tests how far the same physics carries on parts that cost tens of dollars and mount on a consumer headset.

## Status

In development for a hackathon demonstration. The first gate is an experiment, run before the full application is built on the through-wall channel: record CSI with the next room empty, then with a person walking, standing, and breathing behind drywall, and verify that the deeper multipath components attenuate in step with the person.

## Intended uses

Search and rescue in smoke or darkness, firefighter situational awareness, elder care and fall response, and any setting where a person who cannot be seen still needs to be found. The system reports that a person is present and where. It does not identify who they are, and it records no images.

## Author

Built by Harold Cooper. Home lab and network architecture: see the My Home Lab and Network Architecture repository.
