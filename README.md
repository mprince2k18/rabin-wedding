# Robin & Isha · Wedding Reception (Bou Bhat)

An animated invitation: a short palki film with music, then the invitation card with directions, a WhatsApp reply and add-to-calendar.

## Put it online with GitHub Pages

1. Create a new **public** repository on GitHub (for example `robin-isha`).
2. Upload these files to the top level of the repository (the files, not a folder):
   `index.html`, `music.mp4`, `thumb.jpg`, `README.md` and `.nojekyll` (optional, it just makes publishing faster).
3. In the repository open **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, and press **Save**.
4. After a few minutes the invitation is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`

## Make the WhatsApp / Facebook preview picture show

Open `index.html` on GitHub (pencil icon to edit), find the line with
`https://YOUR-USERNAME.github.io/REPO-NAME/thumb.jpg`
and replace `YOUR-USERNAME` and `REPO-NAME` with your own. Commit the change.

## Personal links for each guest

Add `#` and the guest's name at the end of the link, using English letters and hyphens instead of spaces:

`https://YOUR-USERNAME.github.io/REPO-NAME/#Farhana-Rahman`

The page then greets them ("Dear Farhana Rahman,"), the film says "Assalamu Alaikum, Farhana Rahman", and their name is already filled in on the reply form. Use the guest's real name, since it is also used in their WhatsApp reply.

## Files

- `index.html` – the whole invitation (film, card, reply form)
- `music.mp4` – the film's music (original, made for this invitation)
- `thumb.jpg` – the picture shown when the link is shared
- `.nojekyll` – tells GitHub Pages to publish the files as they are
