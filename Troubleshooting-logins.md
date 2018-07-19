If you are unable to login to a device that was previously working with Crypt, the Crypt.bundle may be damaged/missing or the authorization database may be damaged.

To reset the authorization database, boot into the Recovery OS, mount the OS volume through Disk Utility and then run the following command:

`rm "/Volumes/Macintosh HD/var/db/auth.db*"`

You may need to replace `Macintosh HD` with the volume name of the disk.


# Notes
Once this has been performed, you will need to either re-install Crypt or re-configure the authorization database.