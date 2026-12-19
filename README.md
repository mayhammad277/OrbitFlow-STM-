# OrbitFlow Dynamics

OrbitFlow lets you follow a satellite in orbit, explore its estimated reentry window and see how much propellant a hypothetical avoidance maneuver could use.

**[Open the live explorer](https://orbit-flow-reentry-h6k4.relaxedbaton32.chatgpt.site/)** · [Pricing and pilot inquiries](https://orbit-flow-reentry-h6k4.relaxedbaton32.chatgpt.site/?pricing=1)

<p align="center">
  <a href="https://orbit-flow-reentry-h6k4.relaxedbaton32.chatgpt.site/?id=45399">
    <img src="./assets/orbitflow-demo.gif" width="448" alt="OrbitFlow finds STARLINK-1255, displays its reentry window and a close approach, then estimates propellant use for two different burns.">
  </a>
</p>

*Recorded on 19 December 2026. The live forecast can change as new orbital observations arrive.*

## Try the demo

Open [STARLINK-1255 (NORAD 45399)](https://orbit-flow-reentry-h6k4.relaxedbaton32.chatgpt.site/?id=45399) or pick one of the ten featured objects. Switch between the globe and map, then drag the playback slider to follow the orbit. Red points show tracked debris at the displayed observation time.

| View | What to look for |
| --- | --- |
| **Forecast** | Compare the estimated reentry date with its uncertainty window. The latitude band shows where reentry is possible. It cannot pinpoint where debris will land. |
| **Collision risk** | Check the predicted separation and relative speed of a close approach. A screening alert alone cannot establish the actual chance of collision. |
| **Maneuvers** | Review fleet-level avoidance counts and change the inputs for a single burn. Fleet totals cannot tell you which burns an individual satellite performed. |

## How much fuel could one burn use?

For a **500 kg** spacecraft with a specific impulse of **300 seconds**, increasing the velocity change from **0.5 m/s** to **1.0 m/s** raises estimated propellant use from **85 g** to **170 g**. Try those inputs in the Maneuvers tab.

These figures illustrate the rocket equation. The satellite’s actual fuel reserves and remaining service life would require operator records to validate. Reentry estimates are experimental and unsuitable for flight operations or emergency decisions.

## Access and pilots

The ten featured objects are free to explore. Full catalog access is available by invitation.

- **Satellite operators** can propose a pilot comparing modeled fuel use with recorded maneuvers and propellant measurements.
- **Satellite insurers** can propose a case review comparing a published disposal plan with the observed trajectory and identifying gaps in the evidence.

[Request access or discuss a pilot](https://orbit-flow-reentry-h6k4.relaxedbaton32.chatgpt.site/?pricing=1). Describe the mission and the question you want to test. Please keep private telemetry and flight logs out of public issues and the inquiry form.
