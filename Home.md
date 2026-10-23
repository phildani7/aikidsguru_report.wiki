
Big Friendly AI: a deep-learning video course for ages 8 to grandpa, built from my own 291-chapter book. Live at aikids.guru (commit 48d0b7a). 72 non-test learner accounts, most from my LinkedIn posts. 8 have done a lesson, 1 new paid user.
What works now
Course site
* The curriculum is 291 lessons in 8 acts, generated from my book's chapter list.
* All 32 lessons of Act 1 are rendered and live, at about 13 minutes each.
* The first 3 are free to any learner with Google sign-in.
* Each lesson is a short track of steps: video → quiz game → written questions → worksheet, plus a coding-notebook stage on three lessons. Learners also get streaks, weekly goals, a lab book and a library of free browser AI tools.
* Has considerable history of Artificial Intelligence from 1950s until 2024 spread through the lessons. History is important for kids to know that AI did not evolve overnight nor it is attributed to one person.
Videos drawn in code
I built my own animation engine instead of using a video template or editor. It is about 1,450 lines of JavaScript, plus about 16,300 lines of scene code for Act 1: 613 scenes in total.
* How it renders. Every frame is drawn on a canvas as a pure function of time. Nothing carries over between frames and there is no randomness, so headless Chrome renders frames out of order on 6 workers in parallel, at about 10 ms per frame. A 15-minute lesson renders in about 5 minutes and encodes in about 10.
* Showing the idea instead of describing it.
    * Lesson 14 pixelates Goldie the goldfish, block by block, until she is a grid of numbers.
    * Lesson 16 shows a vector as a pizza order where every slot always means the same topping.
    * The Loss Monster eats wrong answers.
    * A confidence dial is very sure and still wrong: it calls a labrador a cat.
    * Lesson 24 projects an infrared dot pattern onto a face to explain face unlock.
    * Lesson 25 draws the same photo in sun, snow and dark to show a model learning the background instead of the cat.
* Kids answer, they don't just watch. Act 1 has 431 "Think" pauses. Each is a 3.8-second countdown ring with soft marimba tocks, placed before the reveal. In YES/NO play-along rounds the kids act as the model. Every lesson opens with a recall question from the previous lesson and ends with a spoken quiz.
* Animation follows the voice. The narration is synthesised and word-aligned. Every animation is keyed to a spoken word, for example "the 2nd time 'socks' is said", so the picture moves exactly when the word lands.
* Sound is synthesised in code too. The marimba, kalimba, harp and felt-piano effects are generated in code and kept soft and low for children. Repeated cues rotate through variants, so no sound plays twice in a row. There is no music bed.
* Reuse. The shared library has about 100 helpers: diary book, phone feed, confidence dial, input→box→output diagram and more. The cast (Bit, Byte, Goldie, Grandma) has 115 cut-out character and prop images. Each new lesson is faster than the one before.
* Speed. First versions of lessons 4–32 were scripted, built and rendered in 4 days (2–5 Oct, 32 commits).
* One command builds a lesson: sound effects, mix, frames, encode, plus a check of the render log for missing cues, missing art or page errors.
Coding notebooks (Colab, added 8–9 Oct)
Act 1 has 3 Python notebooks. Each is its own stage on the lesson track, right after its video: lesson 3a, 11a and 18a. Each has its own walkthrough video on YouTube, and an illustrated PDF guide shows how to open Colab the first time.
* Meet the Cells (lesson 3). What a notebook is, variables, a loop that draws a pyramid, a launch countdown, and Byte the rule robot getting stuck on an animal he has no rule for.
* Sort 30 Socks (lesson 11). The socks from the video, sorted 3 ways (by colour, size and stripes), with a bar chart for each. The learner writes their own rule, then the notebook finds which question splits the socks best.
* Be the Box (lesson 18). Inputs and outputs as functions: a box that doubles, chained boxes, a vending-machine box. A mystery box the learner has to crack, and a checker that tests their guess on many numbers.
No neural networks in Act 1, just Python a 9-year-old can change and rerun. The notebooks are generated from one build script, which executes all three to prove they run before they are published. 37 more notebooks are planned for Acts 2–8.
An AI tutor that never scores
* Act 1 has 96 open-ended questions taken from the book. The learner writes an answer, and Claude replies to their reasoning, never says "wrong", and ends with a "try this" suggestion.
* The next lesson opens once every answer has a reply.
* Answers and quiz picks are saved to the account, with the version of the question they answered.
Worksheets
* 32 printable worksheets are generated from the same source as the videos, so the quiz and experiments always match what the child saw.
Payments that can't be faked from the browser
* Checkout is routed by location: Cashfree in India (UPI/cards) and Paddle elsewhere.
* Prices are $79 / ₹4,999 for the full course and $29 / ₹1,999 for Act 1.
* The database decides who can watch paid lessons: paid video URLs are never sent to a non-buyer. Refunds are self-serve within 14 days, with no form.
Admin
* Role changes go through an admin-only database function, which refuses to demote the final administrator.
* The admin view shows each learner's progress: lessons done, watched and written.
Growth (the last two weeks)
* Affiliate programme (14 and 21 Oct): referral codes, 30% commission, and payouts that lock exact rows (work in progress). A commission can never block a purchase, and a payout is available only after the refund window.
* Print/Kindle publishing kit (13 Oct): the complete book as a 10-volume series. Book 1 = Act 1.
* 20 A5 school-visit cards (17 and 21 Oct), each with a staff-room cartoon.
* Launched: a Product Hunt launch, three YouTube ads, an Udemy listing kit and a River Rush boat-race game with online leaderboards.
Who uses it
* Most learners found the course through my LinkedIn posts.
* 72 accounts, excluding my 6 test accounts: 8 started a lesson, 5 wrote answers to the tutor, 1 new paid learner.
* One learner completed 20 lessons with 20 tutor-reviewed answers over 6 weeks, most recently on 19 Oct. This is my daughter learning and also live testing all the features as she goes.
* One learner watched 8 lessons in 2 days (21–22 Sep). There is one 5 star review and the course is well appreciated.
* One finished lesson 1 and wrote an answer
* 2 watched lesson 1 and wrote an answer.
* 3 watched lesson 1 only. Three new learners joined on 21 Oct, and one watched lesson 1 the same day.
* The honest result: 54 of the 72 sign-ups arrived in four bursts, after my LinkedIn posts. 0 of those 54 started a lesson. Of the 18 who joined on other days, 8 started (44%). A post can bring sign-ups, but a sign-up isn't a learner. I'm now testing school visits and follow-up messages to the people who signed up.
What I tested and what happened
* Fresh-account run: 773 of 773 steps passed — sign-up, lesson 1, quiz, answer, tutor reply in 3 s, lesson 4 stays locked unpaid, notebook opens in Colab.
* Tutor check: 18 of 18 sample answers got a reply that named the learner's own idea, 0 said "wrong".
* The voice pipeline checks itself. The AI voice once returned lesson 12's title line at 67 seconds, then at 131 seconds. The pipeline now flags runaway takes, trims doubled takes and backs off on quota errors.
* Lesson 21 crashed at render because it used a helper that wasn't shared. I wrote checkrefs.py, which lists every missing helper before a build. A bad arc radius had cut lesson 15 to 40 seconds, so the engine now clamps negative radii and the build flags renderer crashes.
* Every lesson is checked visually before encoding. I render a contact sheet of stills at every Think pause and at 3 points per scene, and look for overlaps and empty scenes.
* Content errors caught in review and re-rendered: a wrong CAPTCHA answer in lesson 10, and reversed jar labels in lesson 2.
* Notebooks are executed end to end by the build script before publishing.
* Answers are tied to the question version. The build fails if a quiz changes under a recorded version.
* Production mistake, 5 Oct. Deploying a checkout that was behind the main branch briefly removed the boat-race game and quiz review. Deploys now require merge, push and a sync check first.
* Bug. A database policy loop stopped learners renaming themselves. Fixed.
* Scale of the work. The site has 106 commits and the canvas-engine video repo has 32. The first video pipeline trials started on 30 Jul. But could do well and scale only after Opus 5.5 was released.
Known limits
* Only Act 1 (32 of 291 lessons) is built. New lessons are planned roughly weekly.
* 1 sale from 72 accounts, and 64 of 72 sign-ups have not started a lesson.
* The narration is an AI voice. Real people appear by name only, never as a likeness.
* Notebooks need a Google account to open in Colab.
What still needs manual input
* I render the videos, verify them and upload them to YouTube and storage with my own scripts. I also deploy with a command-line deploy myself.
* Role changes, affiliate payouts and the full-access allow list are done by me in the admin view or the database.
* The Teacher Pack is by enquiry, and school visits and support email are answered by a person.
https://aikids.guru/
