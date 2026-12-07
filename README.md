# lucyobrien.com

Plain HTML and CSS. Nothing to install or build.

## Colors and fonts

The first two lines of `styles.css` choose the color scheme and the font for your name:

    @import url("themes/red.css");      /* or themes/pink.css */
    @import url("fonts/archivo.css");   /* or bodoni, six-caps, gloock, big-shoulders, italiana */

## Photos

- Performance photos scroll on the home page (`index.html`). Put a new photo in `img/`
  and copy one of the `<img>` lines, changing the file name and the alt description.
  Resize photos to about 1200px tall first so the page stays fast.
- Headshots are on `headshots-resume.html`, each with a download link.

## Fill in your content

Anything in [square brackets] is a placeholder, shown in a muted color.
Replace the text and remove `class="todo"` from that tag. When you're done,
delete the `.todo` rule near the bottom of `styles.css`.

- About: `index.html`
- Resume: `headshots-resume.html`. The PDF is `resume.pdf`; replace that file to update the download.

## Add a video later

Upload the video to YouTube (Unlisted is fine). Its link looks like `https://youtu.be/AbCdEf12345`;
the part after `youtu.be/` is the video ID.

You can do this right on github.com, no download needed:

1. Open your repo, click `media.html`, then the pencil icon (Edit).
2. Find the Singing section. Copy one whole `<div class="clip"> ... </div>` block and paste it
   where you want the new video to appear.
3. In the pasted block, replace the old video ID with the new one in all three places, and change
   the song and show names.
4. Click "Commit changes". The live site updates in a minute or two.

To add your reel when it's ready, find the comment that starts `REEL:` near the top of the page
and follow the instructions there.

## Contact form

Messages go to your inbox through Formspree (form ID `xwlldkoo`, set in `contact.html`),
so your email never appears on the site. Manage submissions and spam settings at formspree.io.
Send yourself a test once the site is live; Formspree may ask you to confirm the first one.

## Put it on GitHub Pages

1. Create a public repo on github.com (for example `lucyobrien-site`).
2. Upload everything in this folder, including the hidden `.nojekyll` file
   (drag the folder contents into "Add file > Upload files").
3. In the repo go to Settings > Pages. Under "Build and deployment" choose
   "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/lucyobrien-site/`.

## Use your own domain

1. Buy the domain (lucyobrien.com, lucyobrienactor.com, etc.) from any registrar.
2. In Settings > Pages, type the domain under "Custom domain" and Save.
   GitHub adds a `CNAME` file to the repo for you.
3. At your registrar, add these DNS records:
   - Four `A` records for `@`: 185.199.108.153, 185.199.109.153,
     185.199.110.153, 185.199.111.153
   - One `CNAME` record for `www` pointing to `<your-username>.github.io`
4. Once the domain checks out (can take up to a day), tick "Enforce HTTPS".
