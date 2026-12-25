KINQUEST: INSTALLABLE APP PACKAGE
==================================

What this is
------------
The same Kinquest app as Kinquest.html, plus the extra files a phone or computer needs to
install it like a real app (its own icon, its own window, and it works with no internet).

Your family data never leaves your device. It is stored by the browser on each device you
use, so the tree you import on your phone is separate from the one on your computer.

Step 1: put the folder on a web site
------------------------------------
The files must be served over https (a normal web address), because phones and computers
only allow installing apps from a web address, not from a file on disk. Easy free options:

  * Netlify Drop: go to app.netlify.com/drop and drag this whole folder onto the page.
  * GitHub Pages: upload the files to a repository and switch on Pages in its settings.
  * Any web host: upload the folder contents so that index.html is at the top.

Keep all of these together in the same folder:
  index.html  manifest.webmanifest  sw.js  icons/ (the folder)

Step 2: install it
------------------
  iPhone / iPad (Safari):  Share button, then "Add to Home Screen".
  Android (Chrome):        menu (three dots), then "Install app" or "Add to Home screen".
  Windows / Mac / Chromebook (Chrome or Edge): click the install icon at the right end of
                           the address bar, or menu, then "Install Kinquest".

Updating later
--------------
Upload the new index.html, then open sw.js and change   const VERSION='kinquest-1';
to the next number (for example kinquest-2). Installed copies then update themselves.

Using Kinquest without installing
---------------------------------
You can always just open Kinquest.html from your computer in a browser. Everything works;
it simply cannot be installed as an app that way.
