## Fix for Thumbs.db madness

1. Run `gpedit.msc`

2. **Win 7:** `User Configuration -> Administrative Templates -> Windows Components -> Windows Explorer`

  **Win 8:** `User Configuration -> Administrative Templates -> Windows Components -> File Explorer`

3. Set `Turn off the caching of thumbnails in hidden thumbs.db files` to `Enabled`

**OR** Via the Registry Editor (not tested!):

**Win 7:** Go to `HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Explorer\`. Within that key edit the REG_DWORD entry “DisableThumbsDBOnNetworkFolders” to the value “1” (the default is 0).

**Win 8:** Go to `HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\`. Create key `Explorer`. Create a DWORD entry DisableThumbsDBOnNetworkFolders and set its value to 1.


