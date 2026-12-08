GARTEN OF BAN BAN TYCOON — V1.1
Activities & Expansion — unofficial fan game

PLAY: extract the ZIP and open index.html, or run npm start and visit http://localhost:3000.
UPDATE YOUR WEBSITE: replace index.html, style.css, game.js, server.js and package.json in your existing Ban Ban Tycoon GitHub repository. Commit and deploy the latest commit on Render. Keep CricDraft separate.

CONTROLS: WASD/arrows to move; select rooms on the map or directory to buy them and upgrade generators; E (or Interact) on a circle to start an activity. Click floor tabs to explore the three floors. Locked rooms cannot be entered.
CLASSROOM: unlock Banbaleena's Classroom, stand on the yellow circle, press E, answer a math question. Correct answers pay $35 initially, rising with correct answers. Incorrect answers pay nothing. Questions get harder and there is a short cooldown.
GYM: unlock Jumbo Josh's Gym, stand on the green circle, press E and finish a 3.5-second workout. Earn $55 initially, more with gym upgrades. Short cooldown after exercise.
PROGRESSION: 18 rooms, increasingly expensive unlocks and upgrades, 20 generator levels per room. No free collect-supplies button. Buy the first generator for $50 to start passive income. Existing five-room saves migrate when using the same website/browser.

TESTING: Node economy and save migration tests passed. Chromium inline-page tests with mock local storage passed for movement, quiz rewards, timed workouts, floor navigation and save writes. Direct localhost browser navigation was restricted; deployment and persistent browser storage were not live-tested.
