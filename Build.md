### Clone

````
git clone --recursive git@github.com:ideaconsult/Toxtree.js.git
````

If already cloned without --recursive, use 

````
git submodule update --init --recursive
````

### Build

Use the `build.sh` script, the jToxKit.js and jToxKit.css will be in `www` subfolder.
````
cd bin
./build
````