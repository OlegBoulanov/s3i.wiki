Download and install latest version of **s3i.msi** from [Releases page](https://github.com/OlegBoulanov/s3i/releases), and run in Windows command line:

```
s3i https://raw.githubusercontent.com/OlegBoulanov/s3i/develop/Examples/Config.ini --verbose --dryrun
```

Output should look like that:
```
Products [1]:
  UselessProduct: https://github.com/OlegBoulanov/s3i/releases/download/v1.0.265/wixExample.msi => C:\Users\username\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.265\wixExample.msi
Install [1]:
  https://github.com/OlegBoulanov/s3i/releases/download/v1.0.265/wixExample.msi
(DryRun) Download 1 product:
  https://github.com/OlegBoulanov/s3i/releases/download/v1.0.265/wixExample.msi
(DryRun) Install C:\Users\username\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.265\wixExample.msi
Save C:\Users\e007754\AppData\Local\Temp\s3i\github.com\OlegBoulanov\s3i\releases\download\v1.0.265\wixExample.json
Elapsed: 00:00:02.4029882
```
