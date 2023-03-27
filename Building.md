# Bootstrapping

Since the codebase reflects itself to build useful metadata (documented options and attributes), it needs to be built twice before it can be used in other projects.

1. Rebuild the solution
2. Run the resultant `Reflector.exe` file in its directory
3. Rebuild the solution again

If you don't bootstrap the executable, it will return an error when trying to run it on other projects.

# TODO OTHER