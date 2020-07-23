If you are unable to login to a device that was previously working with Crypt, the Crypt.bundle may be damaged/missing or the authorization database may be damaged.

To reset the authorization database, boot into the Recovery OS then: 

* Open Disk Utility and mount Macintosh HD, and if you see it, Macintosh HD - Data
* Close Disk Utility
* Open Terminal from the Utilities menu at the top of the screen
* Run the following command: `rm "/Volumes/Macintosh HD/var/db/auth.db*"`
  * You may need to replace `Macintosh HD` with the volume name of the disk if you have changed it







# Notes
Once this has been performed, you will need to either re-install Crypt or re-configure the authorization database.