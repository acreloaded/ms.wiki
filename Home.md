AssaultCube Reloaded MS Specs
===
Thank you for your interest in the AssaultCube Special Edition Master-Server.
Due to some privacy sensitive data (such as admin passwords), the master-server source code is not available to be maintained. Instead, some samples, and specifications will be made available.

You should use URL rewrites (such as .htaccess/apache ones)

Mandatory
---
* /cube - requested by the clients, must comply with:
    * current_version <AC_VERSION> <PROTOCOL_VERSION>
    * if unsure, use "current_version 1 1"
* /connect/<ip>/<guid>/<nick>
* /reg(ister)/<proto>/<port>

Auth (optional, but desirable)
---
* /auth/<id>
* /auth/<id>/<answer>

Optional
---
* /json
* /bans
