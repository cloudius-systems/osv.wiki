Make sure you have release tag checked out:

```
$ ./scripts/osv-version.sh 
v0.08
```

Clean up your working tree:

```
$ git clean -x -f -d
```

Update submodules:

```
$ git submodule update --init -f --recursive
```

Build Capstan images:

```
$ ./scripts/build-osv-release capstan
```

The command builds Capstan images in ``build/release/capstan``.

Build standalone images:

```
$ ./scripts/build-osv-release standalone
```

The command builds standalone images in ``build/release/standalone``.

Upload Capstan images:

```
$ ./scripts/upload-capstan-release
```

Upload standalone images:

```
$ ./scripts/upload-standalone-release
```