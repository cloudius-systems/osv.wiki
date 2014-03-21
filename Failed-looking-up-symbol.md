A `failed looking up symbol` error may result from a missing libc symbol. 

You can use the script `scripts/check-libcfunc-avail.sh` to list the required libc functions for your project.

You can add the needed function to OSv yourself, or post your error message to the [osv-dev mailing list](https://groups.google.com/forum/#!forum/osv-dev).

## Example of adding a missing function

[https://github.com/cloudius-systems/osv/commit/00a2284f1c1bdfc9fb02158cbc509a75b8a47c51](libc: Add alphasort() function)