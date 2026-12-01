PHOTOGRAPHY ADDICTED — WEBSITE FILES

Main website file: index.html
Brand name: Photography Addicted
Photographer: Ayon Kumar

HOW TO PREVIEW
1. Open this folder on your computer.
2. Double-click index.html.
3. It should open in your browser.

HOW TO ADD PHOTOS
1. Put your optimized JPG or WebP photos in the images folder.
2. The HTML gallery currently contains its own sample/placeholder layout. Replace the relevant gallery tile in index.html with an image element, for example:

<div class="tile" data-category="nature">
  <img src="images/flower.jpg" alt="Flower after rain">
</div>

Category values: nature, macro, astro, landscape, wildlife, portrait, street.

PUBLISH WITH GITHUB PAGES
1. Create a PUBLIC repository named exactly:
   ayonkumar124-creator.github.io
2. Upload index.html to the repository root (not inside another folder).
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select Branch: main and Folder: / (root), then Save.
6. Wait for deployment; the site URL will be:
   https://ayonkumar124-creator.github.io

This is a static website. It does not have a private admin panel or server-side photo upload. To change content or photos, edit the files and upload the updated files again.
