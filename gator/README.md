# Hungry Gators (Rabbit R1 creation)

A tap-and-chomp game for Ariel. Hungry alligators wait at the bottom of the screen, one per lane. Food drops down the lanes (pizza, sushi, pickles, apples, cookies, cupcakes and more) and rocks drop too. Tap a lane when the food gets close and that alligator opens wide and gobbles it up. Don't eat the rocks!

- **Lanes:** sometimes 1 lane (a speed test: food falls a little faster), sometimes 2, sometimes 3. The number of lanes changes every few foods. The whole lane is the tap target, not just the alligator, so it's easy to hit.
- **Eat the food:** the alligator opens wide, chomps, hearts pop out, and the voice says the food's name (when Ariel Learns has a clip for it) plus "Yum!" or a cheer. A star flies to the top.
- **Rocks:** tap a lane with a rock in it and the alligator bites the rock: crunch, a head shake and "Try again!" (no star lost). Leave the rock alone and it sinks with a happy ding and sometimes a cheer.
- **Missed food** just splashes into the water. No penalty.
- **5 stars wins:** fanfare, confetti and a dancing alligator. Tap to play again.
- **Grows with her:** the first game is slow with one thing falling at a time, and the alligator glows when food is close to show her when to tap. Each win makes the next game a bit faster, with more rocks and more lanes. Wins are saved on the device (`arielGators` in localStorage).
- 🏠 goes back to the start screen. On the R1 the side button starts the game, and with one lane it also chomps.

## Sounds
Voice clips are copies of Ariel Learns' recorded voice (`audio/voice/`, Qwen3-TTS VoiceDesign on the Mac mini). Chomps, crunches, plops and the fanfare are made on the fly with Web Audio.

## Art
The alligators are original SVG drawings seen from above (snout pointing up the lane, wagging tail, some wear a bow, flower or heart); the rocks are SVG too, both in `index.html`. Foods are emoji (🥒 is the pickle, 🍣 the sushi).

## Install on the R1
1. On the R1: open the creations card → create → "add via QR code".
2. Scan `install-qr.png`.

The QR holds the JSON in `creation.json`. Live at https://loci03.github.io/r1-toy-phone/gator/
