# Audio Project Manager

## Background
Music production traditionally relied on expensive hardware and software, but has gradually become democratized and distributed with laptops such as GarageBand. However we still lack a standardized way to configure music projects, to download and install audio plugins (commonly VSTs). Many existing solutions are closed and copyrighted, created by companies in order to distribute their own paid plugins. Most musicians resort to using multiple pieces of software, browsing multiple websites, downloading potentially wrong formats, and having to install them using different guides and formats.

## Solution
Audio Project Manager is a free and open-source package manager for audio projects. Using a standard configuration format, musicians and producers can define and share project metedata and audio plugins.

## Features
* Search for audio plugins by name, category etc
* Install a compatible audio plugin with a single command
* List all audio plugins which your project depends on
* Control audio plugin versions, including upgrading/downgrading
* Share audio plugin configurations, making audio projects reproducible

## Package manager pattern
This type of solution is not a new concept, it's already commonly used in web development such as:
- JavaScript has [npm](https://docs.npmjs.com/)
- Python has [pip](https://pip.pypa.io/en/stable/)
- Java has [maven](https://maven.apache.org/)
- Ruby has [gems](https://guides.rubygems.org/)
- Php has [composer](https://getcomposer.org/)