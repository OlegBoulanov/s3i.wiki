## Self Test

Download and install `s3i.msi` from the [latest release page](https://github.com/OlegBoulanov/s3i/releases/latest). Then, run the follwing command in Windows (or Linux) Command Line window:

### Dry run
```
C:\Users\olegb\> s3i https://raw.githubusercontent.com/OlegBoulanov/s3i/develop/Examples/Config.ini --verbose --dryrun
```

Output should be similar to that:
```
Products [1]:
  UselessProduct: https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi => C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.msi
    UselessProperty = doing nothing at all
Uninstall [1]:
  https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi
Install [1]:
  https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi
(DryRun) Uninstall C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.msi
(DryRun) Download 1 product:
  https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi
(DryRun) Install C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.msi
Save C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.json
Elapsed: 00:00:00.8382180
```
Also, one file is created in your %TEMP% directory:
```
C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.json
```
Linux directory will be different, but still user-specific.

### Test wixExample installation

If you remove `--dryrun` option, real installation will be attempted ... and may fail - if my example configuration file and releases go out of sync, 
which is quite possible (as a side effect of continuous integration and manual intervention of cleaning out outdated releases). 

To fix it, just download config file, and edit product URI, pointing it to one of the latest versions of `wixExample.msi` on Releases page:
```
[$products$]
UselessProduct = https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi
[UselessProduct]
UselessProperty = doing nothing at all

```
And run again with that local file:
```
C:\Users\olegb> s3i C:\Users\olegb\AppData\Local\Temp\s3i\config\Config.ini --verbose
Products [1]:
  UselessProduct: https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi => C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.msi
    UselessProperty = doing nothing at all
Install [1]:
  https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi
(Execute) Download 1 product:
  https://github.com/OlegBoulanov/s3i/releases/download/v1.0.267/wixExample.msi
(Execute) Install C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.msi
Save C:\Users\olegb\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.267\wixExample.json
Elapsed: 00:00:16.5867625
```
This time wixExample should be installed