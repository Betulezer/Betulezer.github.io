# Late for Lab: Betül's Işık Campus Run

A game where you try not to be late for lab class.

**Play:** [index (1).html](<index (1).html>)
**Made by:** Betül Ezer · 25MISY1101

<img width="934" height="436" alt="Screenshot from the game" src="https://github.com/user-attachments/assets/e0542713-e841-410b-a291-f57b0a052fcf" />

## Concept

*Late for Lab* is a 3D endless runner, played in the browser, about a student running across the Şile campus because she's late for class. It's made for students who know campus life: the security gate, club fair booths, midterm week, the absence limit and the fear of missing the shuttle are the game itself. What sets it apart from an ordinary runner is that it tells a small two-stage story: in Stage 1 you make it to the Computer Lab and take your seat, and in Stage 2 you leave the lab and run for the shuttle.

## Signature interaction

The moments players remember are the **"Absence Lives" system** and the **lab entrance scene**.

- The player has 2 absence rights. Hitting an obstacle costs a heart, the camera shakes, and a swinging **"ATTENDANCE – ABSENT – WARNING!"** attendance sheet appears on screen. When both are gone, the attendance sheet floats in front of the character and the game ends with a "FAILED!" screen.
- After 1,400 meters, control is taken away from the player: the character walks into the building, the exterior fades out, the classroom interior (desks, computers, whiteboard) appears, and Betül sits down at an empty desk. The instructor says, "Right on time, Betül!"
- Instructors along the way warn you in speech bubbles; the last one hands you a **shield** 300 meters before the finish (it blocks the next hit).
- Collected coffees are spent in a **wardrobe / shop** screen: hats, T-shirts, bags and sweatshirts can be bought and are shown on the character in 3D.

**How it works:** The character runs on 3 lanes. `← →` / `A D` changes lanes, `↑` / `W` / `Space` jumps, `↓` / `S` slides; on mobile it's played with swipes. There are three obstacle types: a low bench (jump), a tall "CLUB FAIR" banner (slide), and a "MIDTERM WEEK" wall (change lanes). Speed increases with distance and obstacles get denser. Collision is checked in 4 small sub-steps every frame, so the character doesn't "pass through" obstacles at high speed.

## Visual language

- **Style:** A low-poly, flat-shaded, toy-like 3D world; the UI uses "sticker" cards with thick dark outlines and offset shadows. I chose this style because I wanted the morning rush to feel fun and warm, and low-poly models run smoothly in the browser, even on phones.
- **Colors:**

  | Color | Hex | Used for |
  |---|---|---|
  | Sunrise peach | `#f3a183` | Sky, fog, background |
  | Deep plum | `#2b2545` | Text, outlines, card shadows |
  | Cream | `#fff8ee` | Cards, paper |
  | Rose pink | `#d9567a` | Title, hearts, bag, roof |
  | Sun yellow | `#ffd86b` | Primary button, character's top, shuttle |
  | Navy | `#004489` | Campus accents, shop items |
  | Mint green | `#3dffa2` | Secondary button, screens, banner |
  | Grass green | `#8fae6b` | Ground |
  | Sand | `#d9c3a5` | Campus path |

- **Typography:** No external fonts are loaded; it uses the system fonts `ui-rounded, "Trebuchet MS", system-ui` for a rounded, friendly look.
- **How I made the visuals:** The only downloaded images in the game are the ones used on the instructor cards. Characters, buildings, trees, the security gate, the classroom and the shuttle are built entirely in code from Three.js primitives (box, cylinder, sphere, cone). Text surfaces such as signs and the attendance sheet are drawn with Canvas 2D and turned into textures.
  - Tool I used: Gemini
  - My style sentence: "Make it look like a game character"
  - Example prompt: "This is Emre Özkan — change this character in the game to match, and add a player card tab to the game that shows their attributes."

## Technologies and libraries

| Technology | What it does in the project |
|---|---|
| **HTML5 / CSS3** | Start screen, HUD (hearts, coffee count, progress bar, campus mini-map), wardrobe/shop and end screens |
| **JavaScript (ES Modules)** | Game loop, lane/jump/slide physics, collision detection, obstacle spawning, stage and story flow |
| **Three.js 0.160** (jsDelivr CDN, `importmap`) | 3D scene, camera, lights (daylight + shadows), fog, all models and camera transitions |
| **Canvas 2D API** | Draws sign, name tag and attendance sheet text and converts it into Three.js textures |
| **Web Audio API** | Generates jump, hit, coffee pickup and win sounds on the fly with oscillators, no audio files |
| **Pointer Events** | Detects swipes on mobile and turns them into lane change / jump / slide |

The whole site is a single `index.html` file; there is no build step.

## How I worked with AI

- **Tools I used:** Gemini — for writing and updating the game code, and for designing the characters and instructor cards.
- **The three most useful prompts:**
  1. "Add the features I describe to the code above. Using the graphics from the Şile stories on https://web.meozkan.com/hafta/12, design a Temple Run–style game. The concept: a student trying to make it to the lab of the Web Design and Programming course taught by Emre Hoca. The game starts at the school's main gate and ends with entering the computer lab. Add instructors too: lab instructor Emre Özkan waits at the classroom door; Habibe Aktay, who teaches the course, warns you to come to Tuesday's class while you're trying to make it; and Şahin Hoca gets angry on the way because you're late. The course allows 2 absences — use them like lives, and lose one on each failed run. In the new stage, she leaves class and catches the shuttle. USE THE SCHOOL MAP."
  2. "Habibe Hoca should be fair-skinned; the main character in the game is Betül, a fair-skinned girl. After a crash, the attendance sheet shouldn't block the view — we should still be able to see our character. [link] The entrance gate should look like the one in this image: the student passes through security and then starts running. At the end of the first stage she enters the computer lab and sits down at a desk, then leaves the lab and runs to the shuttle. In the shuttle stage, Şevval Terzi should say 'Run! If we don't make it, should we take the 139T?' — add these in English too."
  3. "Also, the girl's hair looks split from the top — make it fall straight, and make the gate grander like in the game I sent, it'll look better. Let us wear and choose what we buy with the coffees we collect — add an extra section like a wardrobe on the start screen with socks, T-shirts, sweatshirts and cardigans. And make the cover a bit nicer, it looks too plain."
- **Something the agent got wrong that I fixed:** When the character sat down, her legs folded the wrong way.
- **The most important design change from the first version to the last, and why:** Changing the school's entrance gate and making the characters more realistic. At first the AI didn't pick up the characters' genders, made the characters Black, and couldn't build the security gate, so the game started directly inside the campus.
- **Something the AI suggested that I didn't accept, and why:** The AI suggested turning it into a classic endless runner with no finish line, where you just chase a high score. I didn't accept it because the whole point of the game is the story: Betül has to actually make it to the lab, sit down at her desk, and then run to catch the shuttle. Without a finish, that story would be lost.

## Challenges and what I learned

- **Missed collisions at high speed:** When the character sped up, it could skip over an obstacle in a single frame. I split each frame into 4 small steps and checked for collisions at every step.
- **The feeling of an endless road:** Instead of making the road infinitely long, I moved the ground along with the character and sent trees and buildings that fell behind back to the front. That way there are always only a few objects in the scene and the game stays smooth.
- **The classroom entrance scene:** Taking control away from the player to walk, turn and seat the character — and smoothly move the camera inside — required a separate game state (`entering_lab`).
- **Retry rule:** When replaying a stage, the coffees collected during that stage had to be removed; I solved this by saving the coffee count at the start of each stage.

## Sources and licenses

- **Three.js** — https://threejs.org · MIT License (loaded via the jsDelivr CDN)
- **Fonts:** No external fonts; the device's system fonts are used.
- **Icons:** The UI icons (☕ ❤️ 👕 🧢 🎒 🧥) come from the device's own emoji font.
- **3D models:** All built in code; no external models.
- **Sounds:** All generated on the fly with the Web Audio API; no audio files.

