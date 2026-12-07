# Reading Jeopardy — Places We Call Home

## Start playing
Open `index.html` in a browser with `questions.js` in the same folder. No installation, account, or network connection is required. A separate self-contained HTML edition is also provided outside this ZIP for quick local play.

## Host on GitHub Pages
1. Create a public repository, for example `reading-jeopardy`.
2. Upload `index.html` and `questions.js` to its root. Commit the files.
3. Open Settings → Pages. Under Build and deployment, select Deploy from a branch, then `main` and `/ (root)`. Save.
4. Open the published URL shown in Pages settings after deployment.

## Classroom play
- Start with two teams; use +/− to choose two to six. Edit names on the scoreboard.
- Select a team, then open a clue. The default countdown is 20 seconds; choose 15, 20, 30, 45 or 60 seconds before opening a clue.
- Teams answer aloud. Select the answering team, reveal the answer, and click Correct or Incorrect to apply the points and close the clue. No score / close marks the clue used without points. The teacher judges responses; the website does not listen to or evaluate speech. Manual +100/−100 buttons are available for adjustments.
- One randomly chosen clue is a Daily Double. The selected team enters a wager (up to the greater of 500 or its current score), then answers.
- Final Jeopardy uses a separate 30-second written response and team wagers. Teams with nonpositive scores may participate with zero wagers. Review the suggested answer and mark each team's response; the winner or tied winners are displayed.
- Reset restores all clues and scores, retaining team names. Game progress is stored locally when the browser permits localStorage; reset before starting a different class. Fullscreen and sound depend on browser permissions. Click Start game to enable audio and play your supplied intro. Selecting a clue stops the intro. Your supplied buzzer sounds at time-out. Your supplied Final Jeopardy track is trimmed and slightly speed-adjusted to fit the 30-second timer, then the buzzer sounds. All three supplied audio tracks are embedded directly in index.html; no separate music upload or repeat selection is needed. Audio settings allows temporary replacement files and restoration of embedded tracks. Use music you have permission to use, especially when publishing publicly. The sound toggle mutes audio.

## Reuse for a new reading
Replace only `questions.js`. Keep the same structure: title, subtitle, five categories each containing five clues (points, question, answer, evidence), and a final clue. Change the title or subtitle for a new reading so it has a separate saved-game state. If reusing the same title and subtitle with different clues, reset the game after updating. The self-contained HTML copy is for the current reading only; use the two-file edition for ongoing updates.

Content: 25 clues plus Final Jeopardy, based on the supplied excerpt of The Book of Unknown Americans by Cristina Henríquez, paragraphs 1–27. Suggested answers are not exclusive; accept equivalent text-supported responses. Not affiliated with the television show.
