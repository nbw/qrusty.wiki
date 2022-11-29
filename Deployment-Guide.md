# Summary

A guide (for me) to remember the deployment steps since the process is a little different than a standard library.

# Instructions

Reference: https://hexdocs.pm/rustler_precompiled/precompilation_guide.html

1. Create a tag and push it to origin:

```
git tag v0.1.6
git push --tags
```

2. Wait for Github Actions to finish, which generates the new compiled nifs. 

https://github.com/nbw/qrusty/actions

3. Generate checksum 

```
mix rustler_precompiled.download Qrusty.Native --all --print
```

The generated file doesn't need to be tracked/committed.

4. Run `mix hex.build --unpack` to check which files are going to be published

5. Publish to Hex with `mix hex.publish`