# Hungry Gators (Rabbit R1 creation)

A tap-and-chomp game for Ariel. Hungry alligators wait at the bottom of the screen. Food floats across the river at the top, left to right or right to left (pizza, sushi, pickles, apples, cookies, cupcakes and more) and rocks float by too. Tap an alligator when the food passes right above it and it stretches its neck way up, mouth wide open, and gobbles it. Don't eat the rocks!

- **Lanes:** sometimes 1 alligator (a speed test: food moves a little faster and she has to time the tap), sometimes 2, sometimes 3. The number of lanes changes every few foods. The whole strip of screen above each alligator is its tap target, so it is easy to hit.
- **Eat the food:** the alligator opens wide, chomps, hearts pop out, and the voice says the food's name (when Ariel Learns has a clip for it) plus "Yum!" or a cheer. A star flies to the top.
- **Rocks:** tap the alligator under a rock and the alligator bites the rock: crunch, a head shake and "Try again!" (no star lost). Let the rock float by and she gets a happy ding and sometimes a cheer.
- **Missed food** just floats away. No penalty.
- **Mash away (like the marble-grabbing hippo game):** a steady stream of food floats by, every tap lunges instantly with a big comic "CHOMP!", taps during a lunge are saved so mashing always chomps, and quick catches build a combo ("x3!") with rising sounds. A 😋 counter counts every bite.
- **Full tummy wins:** a star for every 3 foods, 5 stars (15 foods) wins with fanfare, confetti and a dancing alligator. Tap to play again.
- **Grows with her:** the first game is slow with the alligator under the food glows to show her when to tap. Each win makes the next game a bit faster, with more rocks and more lanes. Wins are saved on the device (`arielGators` in localStorage).
- 🏠 goes back to the start screen. On the R1 the side button starts the game, and with one lane it also chomps.

## Sounds
Voice clips are copies of Ariel Learns' recorded voice (`audio/voice/`, Qwen3-TTS VoiceDesign on the Mac mini). Chomps, crunches, plops and the fanfare are made on the fly with Web Audio.

## Art
The alligators are original SVG drawings seen from above (snout pointing up the lane, wagging tail, some wear a bow, flower or heart); the rocks are SVG too, both in `index.html`. Foods are emoji (🥒 is the pickle, 🍣 the sushi).

## Install on the R1
1. On the R1: open the creations card → create → "add via QR code".
2. Scan `install-qr.png`.

The QR holds the JSON in `creation.json`. Live at https://loci03.github.io/r1-toy-phone/gator/
