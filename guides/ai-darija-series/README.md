# How to make an AI series in Darija (the steps I used)

Test episode: "Lalla Maticha f l-hanout". A tomato (Lalla Maticha) complains to a potato (Si Batata, the shop owner) about prices. 12 seconds, 3 shots.

Tools: Claude, ElevenLabs. That's it.

From the 2-part Reel on Instagram [@liaichi.ai](https://www.instagram.com/liaichi.ai/).

## 1. The story (Claude)

Ask Claude for a series, not a single video. Every episode is short (about 8 seconds per scene) and ends on something that makes people wait for the next one: that's the hook.

Prompt to start (template):
> Write a short comedy series in Moroccan Darija with 2 characters: [character 1] and [character 2], in [a Moroccan place]. Each episode is 2 or 3 scenes of about 8 seconds, with one or two lines of dialogue per scene. Each episode follows from the one before and ends on a hook that makes people want the next episode. Give me episode 1 first, with the dialogue in Arabic script.

What we got for episode 1:
- Maticha: واش أ سي بطاطا، شنو هاد الغلا؟ البارح كان الكيلو بخمسة دراهم!
- Si Batata: آ لالة ماطيشة، اليوم نتي اللي غالية، ماشي الخضرة.

## 2. The characters (one image first, then the same image as reference)

Make ONE wide image with all the characters and the place. Then, for every new scene, give that same image as the reference so the characters stay the same.

Wide shot prompt:
> Vertical 9:16 cinematic 3D animated film still, Pixar-like quality, warm afternoon light. Inside a small traditional Moroccan neighbourhood grocery shop (hanout): wooden shelves packed with tea boxes, olive oil bottles, sugar cones, bread on the counter, a hanging scale, green zellige tiles on the lower wall. Two anthropomorphic vegetable characters with expressive human faces and arms: on the left, LALLA MATICHA, a plump ripe red tomato woman in her fifties, green stem on top like a hair bun, wearing a pastel pink Moroccan djellaba and gold hoop earrings, hands on hips, outraged expression, holding a woven straw shopping basket. On the right behind the counter, SI BATATA, a round brown potato shopkeeper with a thick black moustache, small red fez, beige apron over a white shirt, calm amused smile. Medium-wide shot, both full bodies visible, characters clearly separated, no text, no letters, no logos, no watermark.

<img src="scene1-wide.jpg" width="260" alt="Wide shot: Lalla Maticha and Si Batata in the hanout">

Close-up prompt (with the wide shot as reference):
> Same film, same character design and same shop as the reference image. Vertical 9:16 close-up of [character], from the chest up, [expression and gesture]. Keep exactly as in the reference.

<img src="scene2-maticha.jpg" width="200" alt="Close-up of Lalla Maticha"> <img src="scene3-batata.jpg" width="200" alt="Close-up of Si Batata">

## 3. The voice (ElevenLabs)

- Model: Eleven v3. Put the tone at the start of the line in brackets: [angry], [calm, amused].
- Use your own cloned voice, or a Darija voice from the ElevenLabs voice library (we used "Ghizlane" for Maticha).
- Write the line in Arabic script: it came out closer to real Darija than Latin letters.

## 4. The motion (ElevenLabs Image & Video)

- Wide shot: Video tab, model Kling, the image as start frame, 5 seconds, 9:16.
  > Slow push-in toward the counter. The tomato woman shakes her head and puts her hands on her hips, the potato shopkeeper smiles and strokes his moustache. Ambient shop sounds, no music.
- Characters talking: Lip sync tab, upload the close-up image + that character's MP3. It moves the mouth on the voice.

## 5. The edit (Claude or Codex)

Give Claude (Claude Code) or Codex the clips and ask it to put them together with ffmpeg: the scenes in order, Darija subtitles, and the sound at the same level. You can also do it in CapCut.

## The real secret

The AI makes the pictures and the edit. The likes come from the story: drama, a courtroom, a family fight, a twist at the end. Spend your time on step 1.
