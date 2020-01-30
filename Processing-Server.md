# The .NET Core Processing Server
## The Natural Language Processer:
When the server receives a request, its content will first be analyzed for key words and preferences. It is very difficult to tell between Artist names, Album Names and Song names and as such every **Name** that we find in the request's text will be treated as an artist name. This is to reduce the search times and junk information gathered.
**Key words** in a request will be mostly things like music generas of which we have a very long and detailed file to check against. More over the processer will check if the identified user specifications are pozitive or negative. What we mean by that is that a user may say something like: _I like rap, but i detest hip-hop..._. In such a case the process will detect the key words rap, which will be a positive key word and hip-hop which will be a negative key word and all searches that will be done based on the extracted preferences list will exclude search results that contain the negative key words in their tags or labels.

## The Song Seeker
The Song Seeker itself awaits a preference list which the Natural Language Proceser will provide based on the users request and will attempt to query the endpoint provided by DBtunes to find tracks that are most suited to satisfy the request list.

First of all the Seeker will query for labels to find their resource links, after that it will then proceed to bring about as much information about them by querying again the endpoint. Once enough information has been brought over the process will then look for track and artist information and proceed to create a JSonLD object for the tracks it has selected.
Yes, the Seeker choses at random a few tracks from each of the artists and tags requested. This is done as to not overwhelm the user with choices.

Once this process is complete, the seeker will place them all in a list, give it a name based on its completion time and then send it back to the main Virto Server.