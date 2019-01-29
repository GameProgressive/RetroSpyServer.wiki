This method requires specific patches to the game you're want to run.

It takes some research to patch the game, and remember that domains that are longer than "gamespy.com" will not work without extensive changes to the application.

This method directly changes the pointing domain (gamespy.com) into an existing domain. Keep in mind that this is the ONLY method that dosen't require SSL patching if the CA certificate is valid.

## Generic Patching (Manually)
Usually the gamespy IPs are inside the main executable. With an HEX editor find "gamespy.com" and replace it with the domain you want. **DO NOT** replace the subdomains (e.g gpcm.gamespy.com) since they're used to communicate with the server.

If your domain name is smaller than "gamespy.com", simply replace the remaining letters with zeros until it fits.