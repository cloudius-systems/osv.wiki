Right now we don't have capstan image for ruby, you'll need to write application module.
You'll need to place application on osv/apps/<app dir>.

You can use following [example](https://github.com/cloudius-systems/osv-apps/tree/master/ruby-sinatra-example) as a starting point.

### Troubleshooting
You'll may see abort() message when you running new ruby programs with untested gems.
See [Problems you may run into section](https://github.com/cloudius-systems/osv/wiki/Porting-native-applications-to-OSv#problems-you-may-run-into) on native application page.