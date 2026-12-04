# Spelling Bee

A classroom spelling game for the smart screen. Students write with a pen or finger, use an on-screen keyboard, or tap letter tiles. Up to 6 teams or players can play at the same time.

## Files

| File | What it is |
|---|---|
| `index.html` | The game. You don't need to change it. |
| `words.js` | The word list and lesson title. **Change this for each new lesson.** |
| `images/` | The pictures for the words. |

## Put it on GitHub (first time)

1. Go to github.com and click **New repository**. Name it, for example, `spelling-bee`. Choose **Public**, then click **Create repository**.
2. Click **uploading an existing file**.
3. Drag in `index.html`, `words.js`, `README.md` and the whole `images` folder. Click **Commit changes**.
4. Go to **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
5. After about a minute, your game is at `https://YOUR-USERNAME.github.io/spelling-bee/`.

## Change the words for a new lesson

1. Upload the new pictures: open the `images` folder on GitHub → **Add file → Upload files**.
2. Open `words.js` on GitHub → click the pencil icon (Edit).
3. Change `LESSON_TITLE` and the lines in `WORD_LIST`. Example:

   ```js
   window.LESSON_TITLE = "Animals";

   window.WORD_LIST = [
     { word: "cat", picture: "images/cat.png" },
     { word: "dog", picture: "images/dog.png" },
     { word: "bird" },
   ];
   ```

4. Click **Commit changes**. Refresh the game page after a minute. If it still shows the old words, press **Ctrl + F5** (Windows) or **Cmd + Shift + R** (Mac).

Tips:
- Picture names must match exactly, including small and capital letters (`Cat.png` is not `cat.png`).
- PNG, JPG and WEBP pictures all work.
- A word with no picture still works: the game says the word out loud.

## Notes

- **Write it** checks handwriting with Google's handwriting service, so the computer needs internet. If there is no internet, the teacher marks each answer.
- Saved results are kept in the browser on the computer you play on.
