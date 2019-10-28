Running `s3i --help` (or with no arguments) will produce output like this:
```
s3i: msi package batch installer v1.2.3.0
 Usage:
  s3i [<option> ...] <products> ...
 Options:
  -h, --help                        Print this help info [False]
  -p, --profile <profile-name>      AWS user profile name [default]
  -x, --prefixes <list>             List of comma separated allowed version prefixes [v,V,ver,Ver]
  -e, --envvar <var-name>           Environment variable name (default command line) [s3i_args]
  -s, --stage <path>                Path to staging folder [/home/olegb/Temp/s3i]
  -c, --clean                       Clear staging folder at startup [False]
  -m, --msiexec <path>              MsiExec command [msiexec.exe]
  -a, --msiargs <args>              MsiExec extra args [/passive]
  -t, --timeout <timespan>          Installation timeout [00:03:00]
  -d, --dryrun                      Dry run [False]
  -v, --verbose                     Print full log info [False]
```
