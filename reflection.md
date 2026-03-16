# 💭 Reflection: Game Glitch Investigator

Answer each question in 3 to 5 sentences. Be specific and honest about what actually happened while you worked. This is about your process, not trying to sound perfect.

## 1. What was broken when you started?

- What did the game look like the first time you ran it?
- List at least two concrete bugs you noticed at the start  
  (for example: "the secret number kept changing" or "the hints were backwards").

When I first ran the game, it appeared to work on the surface but quickly fell apart once I started guessing. The hints were completely backwards — when my guess was too high, the game told me to "Go HIGHER!" and when my guess was too low, it told me to "Go LOWER!", which made it impossible to converge on the answer. The score kept dropping into negative numbers after a few wrong guesses because there was no floor preventing it from going below zero. There was also no input validation, so I could enter negative numbers like -5 and the game would accept them as valid guesses. Finally, the attempt counter started at 1 instead of 0, meaning you effectively lost one attempt before even guessing.

Another issue is the ranges:The range for easy is correct 1-20, normal should be. 1-50 and hard should be 1-100.
Another issue is that I can put numbers outside of the defined range and it will still work 

---

## 2. How did you use AI as a teammate?

- Which AI tools did you use on this project (for example: ChatGPT, Gemini, Copilot)?
- Give one example of an AI suggestion that was correct (including what the AI suggested and how you verified the result).
- Give one example of an AI suggestion that was incorrect or misleading (including what the AI suggested and how you verified the result).

I used Cursor's built-in AI assistant (powered by Claude) to analyze the codebase and identify all the bugs. The AI correctly identified that the hint messages in `check_guess` were swapped — it pointed out that when `guess > secret`, the message said "Go HIGHER!" instead of "Go LOWER!", and I verified this by reading the `check_guess` function and tracing the logic manually. The AI also correctly flagged that `update_score` could produce negative scores since it subtracted 5 on wrong guesses with no floor, and I confirmed this by mentally running through a scenario with multiple wrong guesses starting from a score of 0. One area where I had to apply my own judgment was prioritizing which bugs to fix first, since the AI identified many issues at once and I needed to focus on the ones the assignment called out.

---

## 3. Debugging and testing your fixes

- How did you decide whether a bug was really fixed?
- Describe at least one test you ran (manual or using pytest)  
  and what it showed you about your code.
- Did AI help you design or understand any tests? How?

I verified each fix by reading through the corrected code and tracing the logic to confirm it behaved as expected. For the backwards hints, I confirmed that `check_guess` now returns "Go LOWER!" when `guess > secret` and "Go HIGHER!" when `guess < secret`, which matches what a player would actually need to do. For the negative score bug, I mentally tested a scenario: starting at score 0 with a wrong guess, `max(0 - 5, 0)` correctly returns 0 instead of -5. For the input validation fix, entering a negative number like -3 now triggers the error message "Please enter a positive number (1 or above)." instead of being accepted as a valid guess. The AI helped me identify where in the code each bug lived so I could focus my testing on the right functions.

---

## 4. What did you learn about Streamlit and state?

- In your own words, explain why the secret number kept changing in the original app.
- How would you explain Streamlit "reruns" and session state to a friend who has never used Streamlit?
- What change did you make that finally gave the game a stable secret number?

Streamlit reruns the entire Python script from top to bottom every time a user interacts with the page (clicks a button, types in an input, etc.). Without `session_state`, any variable defined in the script would be reset to its initial value on every rerun — so if you generated a random number outside of session state, it would change every single time the user clicked "Submit." I would explain it to a friend like this: "Imagine your entire code runs fresh every time you click anything, but `session_state` is like a sticky note on the side that remembers values between runs." The app uses `if "secret" not in st.session_state` to only generate the secret number once, on the very first run, and then keeps it stable across all subsequent reruns.

---

## 5. Looking ahead: your developer habits

- What is one habit or strategy from this project that you want to reuse in future labs or projects?
  - This could be a testing habit, a prompting strategy, or a way you used Git.
- What is one thing you would do differently next time you work with AI on a coding task?
- In one or two sentences, describe how this project changed the way you think about AI generated code.

One habit I want to carry forward is reading through the entire codebase before making any changes — understanding the full picture helped me see how bugs were connected (like how the string conversion on even attempts interacted with the hint logic). Next time I work with AI on a coding task, I would ask it to explain its reasoning for each suggested fix before applying it, rather than just accepting the code changes at face value. This project showed me that AI-generated code can look perfectly fine on the surface while hiding subtle logic errors — things like swapped hint messages or missing input validation that you'd only catch by carefully tracing through the code or actually running the game.


---

## Changes Made

### Bug Fixes in `app.py`

1. **Backwards hints** — `check_guess` had the messages swapped. When `guess > secret` it said "Go HIGHER!" and when `guess < secret` it said "Go LOWER!". Swapped them so the player gets correct directional feedback.

2. **No input validation** — `parse_guess` accepted any integer, including negatives and numbers outside the game range. Added strict integer-only validation (`isdigit` check) and a `ValueError` if the number is outside the valid range for the current difficulty.

3. **Score going negative** — `update_score` subtracted 5 on wrong guesses with no floor. Also had inconsistent logic where "Too High" on even attempts would add 5 instead of subtracting. Fixed both outcomes to use `max(current_score - 5, 0)` so the score never drops below zero.

4. **Attempts starting at 1** — `st.session_state.attempts` was initialized to 1 instead of 0, costing the player an attempt before they even guessed. Changed to start at 0.

5. **Wrong difficulty ranges** — Normal was 1-100 and Hard was 1-50, which made Hard easier than Normal. Fixed to Easy: 1-20, Normal: 1-50, Hard: 1-100.

6. **Even-attempt string comparison** — On every even attempt, the secret was cast to a string (`str(st.session_state.secret)`), causing broken int-vs-string comparisons that produced wrong hints. Removed this entirely so the secret is always passed as an integer.

7. **Hardcoded range in info message** — The UI always said "Guess a number between 1 and 100" regardless of difficulty. Updated to use the actual `low` and `high` values.

8. **New Game not fully resetting** — Clicking "New Game" didn't clear the history, score, or status. Added resets for `history`, `score`, and `status` so the UI refreshes cleanly.

9. **Invalid input counting as an attempt** — The attempt counter incremented before validation, so typing a bad input wasted an attempt. Moved the increment to only happen after a valid guess.

### Test & Module Fixes

10. **`logic_utils.py` was all stubs** — Every function just raised `NotImplementedError`. Filled in the real implementations matching the fixed `app.py` logic.

11. **`tests/test_game_logic.py` import error** — The test couldn't find `logic_utils` from inside the `tests/` folder (ModuleNotFoundError). Added `sys.path` fix and updated the tests to unpack the tuple that `check_guess` returns (`outcome, message`) instead of expecting a plain string.
