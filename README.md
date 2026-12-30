personal project, not related to Valve.

how it work:
it just take screenshot of ur screen every 1 sec using windows gdi and use opencv to check for the green color of the accept button (BGR around 72,173,44 to 92,193,64).
then it find the biggest green area on screen, if the area is bigger than 500 it move mouse to the middle of it and left click with SendInput.
after click it wait 3 sec and do the loop again. no memory reading or anything like that.
