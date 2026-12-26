# Pocket Duty Roster – home-screen icon pack

Contents

* icon.svg                  – master artwork
* icon-512.png / icon-192.png – Android / Chrome
* apple-touch-icon-180.png  – iPhone / iPad
* favicon-32.png            – browser tab
* manifest.webmanifest      – app name, colours and icons
* index.html                – tiny wrapper page that opens the roster full-screen (edit ONE line)

How to get a real app icon on phones (uses your free GitHub account)

1. On github.com create a NEW public repository, e.g. "pocket-duty-roster" (separate from the solver repository).
2. Open index.html in Notepad. Replace PASTE\_YOUR\_WEB\_APP\_URL\_HERE with your web app link (the one ending in /exec). Save.
3. In the repository: Add file -> Upload files -> drag ALL files from this folder -> Commit.
4. Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main, folder: / (root) -> Save.
5. After a minute GitHub shows your page address: https://YOUR-USERNAME.github.io/pocket-duty-roster/
6. Give doctors THIS address instead of the long script.google.com link.

   * Android (Chrome): open the address -> menu (three dots) -> "Install app" / "Add to Home screen".
   * iPhone (Safari): open the address -> Share button -> "Add to Home Screen".
The icon and the name "Duty Roster" then appear on the home screen and the app opens full-screen.

Notes

* The page only contains your web app link; all data stays behind the doctors' mobile number + PIN login.
* If "Keep me signed in" does not stay ticked after closing the app on an iPhone, tell me – some iPhones restrict storage inside embedded pages.
* Optional: in Code.gs there is a line  const ICON\_URL = '';  Paste the public link of icon-192.png (for example the raw GitHub link) to show the icon in the browser tab.

