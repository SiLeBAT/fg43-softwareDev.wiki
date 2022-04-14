# Local Development Practices
## Test changes of packages (e.g. fg43-ne-server dependency) before publishing them 
Lets say you have a dependency 
```
"package-xy": "^1.1.3" 
```
in your project and you want to test your changes to **package-xy** before publishing a new version (e.g. 1.1.4). Lets assume that this package is in a local repo with a path `../package-xy` relative of your current project folder. 

You run simply
```
npm install file:../package-xy
```
npm will create a symlink to that folder.

Now you can test your changes. Please note that you have to change back the dependency after publishing of the new **package-xy** version by using e.g.:
```
npm install package-xy@"^1.1.4"
```
## Testing context security policies of fg43-ne-server in local environments
The fg43-ne-server is setting some Context Security Policies which are usually not transmitted to the user in a client server scenario due to use of local proxies.

One solution to that problem is to integrate the client build in the server build for e.g. by using
```
ln -s ~/git/fcl-client/public ./lib/ui/server/public 
```
Instead of calling `localhost:4200` on your browser you need know to call `localhost:3000`.