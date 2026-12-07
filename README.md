# bcss-email-assets

Public images and templates for blueCaribou Software Solutions email signatures.

Everything here is public so that email recipients can load the images. Only put files here that are meant to be seen by anyone.

## Structure

```
email-signature/
  bcss-logo-240.png        Square logo, 240x240 (displayed at 120x120)
  chad-jongeneelen.html    Chad's signature (Signature 2027)
```

Add one HTML file per person in `email-signature/`, named `firstname-lastname.html`, copied from an existing one.

## Image addresses

Signatures load images from:

```
https://raw.githubusercontent.com/chadjj34/bcss-email-assets/main/email-signature/<file>
```

Do not rename, move or delete an image once a signature uses it. Emails already sent still point to the old address, so the logo would break in them. To change the logo, add a new file with a new name and update the signatures.

## Installing a signature in Gmail

1. Open the person's HTML file in a web browser (download it, then open it).
2. Select all (Ctrl+A) and copy (Ctrl+C).
3. In Gmail, go to Settings > See all settings > General > Signature, create or select the signature, paste into the editor (Ctrl+V) and click Save Changes.

Do not paste the HTML code itself; Gmail's editor only takes the formatted version.
