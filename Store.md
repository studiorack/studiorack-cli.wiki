Hosting to store code and multiple versions.

## Requirements
The store should be:
* Secure, so that it will be trusted
* Scalable, to handle many more plugins
* Low cost, otherwise costs will needed to be passed down to end users

## Investigation
Looked at npm packages which require platform binaries for example:
https://registry.npmjs.org/ffmpeg-static

You can see that binary packaged are downloaded using a script:
https://github.com/eugeneware/ffmpeg-static/blob/master/install.js#L141

The script simply refers to a GitHub release, with a naming convention for versions, platforms and binary type:
https://github.com/eugeneware/ffmpeg-static/releases/download/${release}/${platform}-${arch}

Going to the releases page we can view previous releases:
https://github.com/eugeneware/ffmpeg-static/releases/

Viewing the Github Workflows we can see builds and releases are automated:
https://github.com/eugeneware/ffmpeg-static/blob/master/.github/workflows/release-binaries.yml

## Solution
Host audio plugin binaries on GitHub. Use GitHub workflow scripts to build releases automatically.