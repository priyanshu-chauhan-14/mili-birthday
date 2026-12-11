MILI'S BIRTHDAY WEBSITE — QUICK SETUP
=====================================

1) Open index.html in a browser to preview the website.
2) Add your photos:
   - Open the website folder, then assets/photos.
   - Put your pictures there and name them photo-1.jpg through photo-6.jpg.
   - In index.html, find the six gallery cards (look for "Add photo 01").
   - Replace each <div class="placeholder">...</div> with:
       <img src="assets/photos/photo-1.jpg" alt="A favourite memory">
     Repeat with photo-2.jpg ... photo-6.jpg.
   - You can add more cards by copying one <figure class="photo">...</figure> block.
   - Update the captions with your real memory descriptions.

3) Add your special song:
   - Put an MP3 file in the assets folder and name it our-song.mp3.
   - Use a song/audio file you have permission to use.
   - The music player is user-controlled; browsers generally block autoplay until a visitor interacts.

4) Personalise the words:
   - Open index.html in a text editor (VS Code is a good free option).
   - Search for sample sentences such as "The beginning", "A day I remember",
     and "Thank you for being a part of my story".
   - Replace them with your own real memories and words.

5) Publish it:
   - For a simple private-by-link share, use a static hosting service such as Netlify Drop
     or GitHub Pages. A link is not password protection: anyone with the link may be able
     to view it, so do not include anything you would not want shared.
   - Upload the whole folder, keeping index.html and the assets folder together.

NOTES
-----
- Birthday countdown is set to December 20, 2026, using the visitor's local time.
- The website is responsive for phones and laptops.
- Fonts load from Google Fonts; an internet connection is needed for those fonts.
- On Netlify, _headers allows the slideshow's inline and CDN scripts but blocks
  the injected badge script. Update the policy if you add scripts from another source.
- This is a starter version with six photo placeholders and one song slot.
