# The new helper

A friendly story game that teaches beginners how to use AI, made with older players in mind. You spend a week training Rusty, a tin robot who takes every instruction literally.

![The start screen, with Rusty the red tin robot waving](screenshot.png)

## What each day teaches

| Day | Lesson |
| --- | --- |
| Monday | Say exactly what you want |
| Tuesday | Share the backstory |
| Wednesday | Ask for changes instead of starting over |
| Thursday | Spot mistakes, and know what to check |
| Friday | Keep secrets private and handle a scam call |
| Saturday | Give an agent a job, the right tools and a limit |
| Sunday | Write a real prompt and earn a certificate |

It has large text in three sizes, one question at a time, big buttons, and light and dark colors. A read-aloud button appears where the browser has a voice.

## Play

Download `index.html` and open it in any modern browser. There is nothing to install.

To play from a link, turn on GitHub Pages for this repository (Settings, Pages, deploy from the `main` branch). The game is then at <https://noclasss.github.io/the-new-helper/>.

Progress and anything typed stay in the player's own browser. The page loads its fonts from Google Fonts. On Sunday, players copy their prompt into the AI helper they like. When the game runs as a Claude artifact, it can also ask Claude directly.

## Change it

Everything is in `index.html`. The stories, questions and answers are plain lists near the top of the script, under `content`.
