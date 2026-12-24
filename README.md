# Chamber of Power Allocation

A power strip that conducts itself like a parliament.

![The app during a vote, next to the printed notice](images/chamber.png)

Computer Room, KISD, winter 2026/27. With Leo Kaminski and Manuel Meyer, supervised by Ben Drusinsky.

## Learning

![Four exercises from the first week](images/exercises.png)

One week of small systems you can read line by line.

- My exercises in BASIC and Smalltalk: kaleidoscopes, a breathing maze, Snake, Pong
- A jump 'n' run that went around our group
- A local language model I set up to talk like a broken radio
- My talk on Ken Isaacs, who gave away building instructions instead of selling furniture

## Ideation

Take an object that is freely available in everyday life, and make it available only on application.

- Fridge, toothbrush or power strip? The strip was the easiest to restrict: one switch, every device
- A classic, annoying authority: a simple request, processed with excessive effort

## Physical prototyping

![Four hardware attempts](images/hardware.jpg)

- First plan: a motor flips the red switch, so everyone sees the decision happen
- For hours the motor didn't move. The board wasn't pushed all the way in
- In the end, a certified plug that switches and measures

## Software

### First prototype

![A conversation with the first prototype](images/first-prototype.png)

I built the "Stromrichter", a strict judge in the terminal, one week before the final app. *Shortened, translated from German.*

- The model talks, the program decides, the switch switches
- At least three arguments, never more than 10 minutes
- If the model fails, the socket stays off

### From four voices to three

![Four voices become three](images/voices.png)

Testing Manuel's app, I noticed two voices arguing about numbers and two about fairness. I suggested merging them.

- Also from my notes: the decision as an A4 page instead of a till receipt

### The final app

![Four of the five steps in the app](images/procedure.png)

An official online service for one power socket: application, pre-check, hearing, deliberation, decision.

- The model writes the speeches, a fixed rule table decides
- Medical and safety needs skip the debate
- A false declaration cuts the supply
- In a tie, the Chair decides

## The exhibition

![Floor plan with the visitor route](images/floor-plan.png)

My plan for the room: pick a device, state your case, collect the notice, pin it to the wall.

## Outcome

![Two printed notices, one denied, one granted](images/notices.jpg)

Every application ends as a decision on one sheet of A4.

- Hair dryer, 120 hours, "just for fun": denied
- Space heater, 15 minutes, "It is below 20 °C in my room": 8 minutes granted
- Deliberating costs electricity too: 1.06 Wh for the heater, printed on the notice

---

[Full documentation](https://manuelmeyer11.github.io/chamber-documentation/) · [App code](https://github.com/manuelmeyer11/chamber-of-power-allocation) (EUPL 1.2). App and crest: Manuel Meyer. First prototype and exhibition plan: Jonathan Schmitz.

First prototype built with Claude. Python, Ollama, llama3.2.
