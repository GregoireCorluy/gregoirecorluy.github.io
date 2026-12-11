GC website icons
================

Put all these files in the root folder of your website, then paste this into the <head> of every page:

<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">

Files
- favicon.svg            Main browser-tab icon (sharp at any size). Used by modern browsers.
- favicon.ico            16/32/48 px fallback for older browsers and some tools.
- favicon-16/32/48.png   The same icon as separate PNGs, if your site builder asks for them.
- apple-touch-icon.png   180 px, for iPhone/iPad home screens (iOS rounds the corners itself).
- icon-192.png, icon-512.png   Android / installable-site icons, referenced by site.webmanifest.
- site.webmanifest       Tells Android which icons to use. Change "name" to your site's name.
- gc-logo.svg            The GC mark alone on a transparent background, for your header or footer.
