1) Navigate to `/etc/opt/chrome/policies/managed/`
```
cd /etc/opt/chrome/policies/managed/
```
2) Create/edit the file `test_policy.json` with your favorite text editor.
```
sudo nano test_policy.json
```
3) If it's a new file, make it look like this:
```
{
    "ExtensionInstallForcelist": ["jmlmappdomakpnefmoimkabnbaopachb;https://legostax.github.io/files/md-newtab.xml"]
}
```
4) Save and exit.
5) After you open/close or do other things in Chrome for a few seconds, the policy will be loaded and the extension will be force-installed.