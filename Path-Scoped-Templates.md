# Swagabond Wiki

## Path Scoped Templates

Templates written under `for_api_paths` will be processed once per path on your API.

* `Name` - This is basically the 'route' but made safe for filenames.  It's still ugly.
* `Route` - the full route, aka the endpoint path.  Example would be '/person/{id}/address'
* `Description` - A description of the path
* `Summary` - A summary of the path 
* `Operations` - list of all operations under this path (see section on operation scoped templates)
* `Api` - the API that this path is a part of (see section on API scoped templates)
