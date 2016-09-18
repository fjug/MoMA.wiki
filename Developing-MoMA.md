If you want to run MoMA from source you will need to clone the main repository and use Maven to compile it.

**Using Eclipse**

In case you are using Eclipse as your development environment, you can simply import the project via 'File - Import... - Existing Maven Projects'.

After importing Eclipse will download all dependencies automatically and you should be able to run MoMA by starting up the class defined in 'MoMA.java'. Note that you will have to set all obligatory CLI parameters.

This can be done by going to 'Run - Run configurations...', selecting MoMA's run configuration on the left, and 'Arguments' on the right. Any line close to:
```
-i /Users/maxmustermann/demopath_pos0_GL04 -c 2
```
should work fine, given you use a valid path.

**Trouble?**

Please drop me (Florian Jug) a line...