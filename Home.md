# # Project Description
When installed as the default browser on a Windows machine, SlingUriffic will redirect incoming URLs to the browser of choice based on Regex pattern matches.

# # What does SlingUriffic do, and how does it work?
SlingUriffic is designed to run as the default web browser on a Windows machine, and will handle all OS referrers to launch the browser. SlingUriffic is not a browser itself - rather, it redirects requests to the browser of choice based on a Regex dictionary match, as configured in the Settings file. The purpose for SlingUriffic is to provide web browser selection based on URL.

## ## Use cases
* * * * * Ensure sites that require IE for compatibility are directed to IE, and everything else to your preferred browser. This is handy in a corporate environment where IE is required for intranet compatibility.
* * * * * Always open certain URLs in "private" mode.

## ## Install/Uninstall
* * * * * The setup for SlingUriffic generates a .reg file that contains the settings to register it as the default web browser. You'll need to double-click the reg file to actually install SlingUriffic.
* * * * * To uninstall SlingUriffic, simply run whatever browser you wish to have the default browser, and make sure to have that browser detect if it is the default. The browser should prompt you to indicate that it is not the default browser and offer the opportunity to re-register itself. After that, you may delete SlingUriffic from your drive and there will be nothing left behind.
* * * * * See documentation for detailed instructions.



