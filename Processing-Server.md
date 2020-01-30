# The .NET Core Processing Server
## The Natural Language Processer:
When the server receives a request, its content will first be analyzed for key words and preferences. It is very difficult to tell between Artist names, Album Names and Song names and as such every **Name** that we find in the request's text will be treated as an artist name. This is to reduce the search times and junk information gathered.
**Key words** in a request will be mostly things like music generas of which we have a very long and detailed file to check against.

## The Song Seeker