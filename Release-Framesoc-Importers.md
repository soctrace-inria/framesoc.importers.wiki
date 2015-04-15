# Releasing Framesoc Importers

Releasing Framesoc Importers means uploading a new version of the soctrace-inria update site and creating a new GitHub release.
This section describes the procedure to do all of this.

## Requirements
Your clones of [**framesoc.importers**](https://github.com/soctrace-inria/framesoc.importers) and [**soctrace-inria.github.io**](https://github.com/soctrace-inria/soctrace-inria.github.io) repositories must be in the same root directory.

For example:

```
./somedir/framesoc.importers
./somedir/soctrace-inria.github.io
```

## Update site creation and upload

- Go to `./somedir/framesoc.importers/fr.inria.soctrace.importers.maven.master/`

- Change the version using a command similar to the following:
```
./change_importers_version.sh 1.2.3
```
Note that the version must have the format `x.y.z`.

- If all is OK, commit and push the modifications related to the new version number.

- Build Framesoc Importers.
```
./maven_build.sh
```

**Note**: the build procedure uses the currently online Framesoc update site.

- If all is OK, upload the generated update site.
```
./upload_importers.sh 
```

## Making a GitHub release

- Go to the Framesoc Importers [release](https://github.com/soctrace-inria/framesoc.importers/releases) page.
- Press *Draft a new release*.
- In the *Tag version* text field, specify the version tag in the format `vx.y.z`, where `x.y.z` must be the same as before.
- In the *Release title* text field, specify the version name using the format `version x.y.z`, where `x.y.z` must be the same as before.
- Optionally describe the release.
- Press *Publish Release*.