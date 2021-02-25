## Summary
Until very recently, the combination of a keyboard, mouse and monitor was the primary form of interaction with computers. As the popularity of mobile devices has increased and the supporting technology has become more economical, the touchscreen has additionally come to be treated as a first-class citizen in the world of human-computer interaction. As computers continue to change form and function, what could the next step in input/output systems be?
## Motivation
**Accessibility:** Not everyone is able to see/read a monitor, type on a keyboard, manipulate a mouse or a touchscreen.<br>
**Safety:** There are many situations where it could be dangerous to use conventional input methods to control a computer, such as while driving a car or even, on the more extreme end, if you are, say, either a hostage or a police officer using a computer-based system as a communication device to communicate with the "good guys," while an armed hostile is in the vicinity.<br>
**Convenience:** More comfortable methods than typing/reading<br>
**Health:** Avoid repetitive motion (carpal tunnel syndrome), don't expose yourself to blue light at night, etc.<br>
## Project Ideas
* Research state-of-the-art interfaces for disabled users, gaming, etc.
* Propose improvements/modifications to these approaches or follow suggested follow-up research lines
* Implementation
  * Develop some type of application to demonstrate some of these ideas
  * Implement device drivers that can utilize these input methods (for instance, a mouse pointer that can be driven by an input method prototyped above)
  * Start with small subset of ideas and add more as time allows
* Specific Input Method Ideas
  * **CV Mouse:** Mouse pointer that is steerable using computer vision to move and click. Could be orientation of face/head, hand gestures, etc.
  * Voice commands/speech-to-text
  * ???
* Specific Ouptut Method Ideas
 * Without custom hardware: audio, ???
 * With custom hardware: haptic feedback, ???

## Software Engineering Notes
 * Following either a spiral or agile approach is suggested.
 * We can dream big at the beginning of the project, but focusing on getting one or two initial ideas implemented first and then expanding to more is a good way to manage risk.
 * Also, by following a more agile-like approach, we can quickly adapt to which ideas work out better/worse and incorporate new inspiration that arises during the course of our research.
 * Language for prototype application is likely python, possibly C++ (particularly if we end up doing drivers)
 * May be possible to integrate with a library like pygame to make our input method generate events rather than have to write drivers.

