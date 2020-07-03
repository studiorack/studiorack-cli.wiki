API list of items with their metadata, which is searchable and filterable

## Investigation
NPM has a registry search:
https://registry.npmjs.com/-/v1/search?text=commander&size=20

And then a registry result containing multiple versions:
https://registry.npmjs.org/commander

The registry contains metadata to point to the stored binaries of a package.

## Solution
Create a searchable list of audio plugins, with key metadata about each one. Linking to the Store to reference the correct download for each platform architecture.