A Foldie Web Link is a link with a URL that has the `https:` scheme but otherwise functions as a [[Foldie Link]].
The web link https://foldie.webli.de/MyHost/mypath/file.txt is handled the same by the Foldie App as foldie://MyHost/mypath/file.txt.

When should you use the longer web version? 
- Some apps do not support clickable links with custom schemes, but https links.
- If you install another app that also registers the `foldie:` scheme, the OS does not know which app should handle the URL, but the web version is securely linked to this app.