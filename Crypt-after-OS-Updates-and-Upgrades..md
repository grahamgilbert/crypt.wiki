By default some macOS updates and upgrades clear the authorizationdb mechanisms array. This will cause crypt to not function, the following script will work in a seperate pkginfo with munki as a separate install check script for whether or not crypt needs to be reinstalled.

``` python
#!/usr/bin/python

from plistlib import readPlistFromString
from subprocess import check_output
import os

'''Checks to see if all the Crypt pieces are in the authorizationdb'''

def get_mechs():
  '''returns a list of all current authdb mechanisms'''
  cmd = ["/usr/bin/security", "authorizationdb", "read", "system.login.console"]
  cur_mech_plist = readPlistFromString(check_output(cmd))
  mechs_only = cur_mech_plist['mechanisms']
  return mechs_only

if not os.path.exists('/Library/Security/SecurityAgentPlugins/Crypt.bundle'):
    # crypt isn't installed we can exit early.
    exit(1)
mechs = ['Crypt:Check,privileged', 'Crypt:CryptGUI', 'Crypt:Enablement,privileged']
current_mechs = get_mechs()
for crypt_mech in mechs:
  if not crypt_mech in current_mechs:
    exit(0)
exit(1)
```