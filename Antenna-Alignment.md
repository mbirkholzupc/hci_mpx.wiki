## Summary
In my previous work in wireless communications, setting up radio systems with directional antennas has always been a much bigger problem than you would expect. It often required a trained engineer to set up the system to achieve even acceptable performance, but the desire is for anyone with a high school education to be able to set it up with little effort. A number of approaches are integrated into many radios, but unfortunately they are very specific to the manufacturer/device. Many of these radios provide an option to can connect an external antenna instead of using the manufacturer-provided integrated antenna. It may be advantageous to de-couple the antenna alignment/installation process from the radio hardware/software itself. Additionally, most approaches make it difficult to determine if the alignment is a local optimum or a global optimum.

An example of the antenna-alignment process and an app can be found here (about 4:00-5:30 in particular): [Example video](https://www.youtube.com/watch?v=pdbTUKFCrDY)

Related projects: [Quick-deploy Positioners](https://www.cambiumnetworks.com/products/backhaul/quick-deploy-positioner/) and [Intelligent Positioners](https://www.cambiumnetworks.com/products/backhaul/intelligent-positioners/) but these depend too much on being integrated with the radio's hardware/software.

## Motivation
**Experience:** From my past life, this is always a very practical problem that seems like it should be easy to solve but isn't. Coming up with a simple, intuitive, accessible workflow that is flexible enough to support multiple technologies could have commercial implications.
**Accessibility:** Previous approaches seen use audio tones, but a user with some hearing loss was unable to hear the tones. Another user was unable to distinguish tones. Some newer approaches have changed to a visual indicator.
## Project Development Milestones
* Detailed report describing the problem and a summary of methods that currently exist (primarily commercial? I'm unaware of research in this field)
* Propose improvements/modifications to these approaches
* Implementation
  * Mock-up application stepping through workflow and modelling user interaction
  * Real-time feedback of signal strength
  * Real-time feedback of signal strength+angle
  * Heat-map (possible improvements: incorporate knowledge of antenna patterns, propose where the user should search to scan ideal amount of space)
![Heat Map](https://github.com/mbirkholzupc/hci_mpx/wiki/images/heatmap.png)

## Particular Concerns
The following issues should be taken into account by a full-featured antenna alignment GUI:
 * Multipath
 * MIMO
 * Polarization (RF)
 * How to give user initial indication of rough direction

## Software Engineering Notes
 * Following either a spiral or agile approach is suggested.
 * We can dream big at the beginning of the project, but focusing on getting one or two initial ideas implemented first and then expanding to more is a good way to manage risk.
 * Also, by following a more agile-like approach, we can quickly adapt to which ideas work out better/worse and incorporate new inspiration that arises during the course of our research.
 * Language for prototype application is likely python, possibly Java/C++ (particularly if we need to run on Android device)
 * Defining a good workflow between user and computer(s) is the key, whether or not we are able to get anything working with real hardware. We should be able to have a very interesting demo even with just simulated data.
 * There may be some interesting AI techniques to apply to heat-map generation (basically a regression problem). It could be very interesting from an HCI perspective to let the model request data points that it wants the user to capture in order to achieve a certain level of confidence that the best value it sees is the global optimum.

## Other Notes
User base:
 * New HAM Radio Operators
 * Software Engineers who are inspired to try projects from hackaday building receivers
 * Non-RF Engineers on field tests
 * Technicians on field tests

Ideas:
 * Reference material for learning
 * Links to resources
 * dBm to mW calculator
 * wavelength calculator
 * Reference material for frequency bands
 * Amplitude/power calculator
 * Free Space Propagation Loss calculator
 * Fresnel Zone calculator
 * Doppler shift calculator
 * Line of Sight Calculator
 * Utility to look up position of/angle to ISS or NOAA satellites

