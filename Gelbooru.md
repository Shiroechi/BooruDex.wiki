List of gelbooru method:

**More detailed description of method read in XML documentation**

# Protected

List:
- ReadPost
- ReadTag

The above method is to process all data from JSON response to output in Models namespace. 

Example: 
`ReadPost` it will copy all relevant value and place it `Post`.

# Public 

List:
- PostListAsync
- GetRandomPostAsync
- TagListAsync

The above method literally as its name, to make request to booru website and return the processed response.

Example:
`GetRandomPost` will return a random `Post` from selected booru website.