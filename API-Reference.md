Base URI is  https://es.lend-to.me/api/. All paths specified below are relative to this

To register an account, first sign in with one of:

Facebook: `/authentication/redirect/facebook`

Twitter: `/authentication/redirect/twitter`

Google: `/authentication/redirect/google`


The response from this call, assuming successful and you allow the OAuth operation, is your JWT authentication token.
This token must be used in all subsequent requests to secured endpoints. The token is used as the value of the 
'Authorization' header. Note that the value for this header must be only the token, without any prefixes (ie
no Token: or Bearer: ).

## Library Operations

### Opening your Library

To do anything, you need to first Open a Library. A Library can be Opened once you've registered.

To Open your Library, POST to `/libraries/`:

    {
	    "Name": "<Name of Library:string>",
	    "AggregateId": "<UserId:UUID>",
    }
Returns [HTTP201] if successful, i.e. library has been created. 

Returns [HTTP400/BadRequest:User has already opened a library] if authenticated user has already opened a library

Calls to List Libraries, List Library Links and Search Libraries (described below) return a '**LibrarySearchResult**':

    {
    	"payload": [{
	    	"id": "<LibraryId:UUID>",
	    	"name": "<Name of Library:string>"
	    },
	    {
	    	"id": "<LibraryId:UUID>",
	    	"name": "<Name of Library:string>"
	    }],
    	"code": 200
    }

A LibrarySearchResult with no records, e.g. a Search that matches nothing, returns the following:
    {
    	"payload": [],
    	"code": 200
    }

### Listing your Libraries
This shows you all the Libraries you Administer (currently only your single 'personal' Library).

To List your Libraries, GET to `/libraries/`

### Searching for Libraries
This is how you find other Libraries, with which to Link.

To Search for Libraries, GET to /libraries/<search string:string>. E.g. `/libraries/Jos`

## Book Operations
All require authentication

### Listing Books

GET to `/libraries/<libraryId:UUID>/books`

Returns BookSearchResult:

    {
    	"payload": [{
    		"libraryId": "<LibraryId:UUID>",
    		"libraryName": "<Lbrary name:string>",
    		"title": "<Book title:string>",
    		"author": "<Book author:string>",
    		"isbn": "<Book isbn:string>"
    	},
    	{
    		"libraryId": "<LibraryId:UUID>",
    		"libraryName": "<Lbrary name:string>",
    		"title": "<Book title:string>",
    		"author": "<Book author:string>",
    		"isbn": "<Book isbn:string>"
    	}],
    	"code": 200
    }

### Adding Books

POST to `/libraries/<libraryId:UUID>/books/add/` with body

    {
    	"Title": "<Book title:string>",
    	"Author": "<Book author:string>",
    	"Isbn": "<Book isbn:string>",
    }

Returns:

[HTTP201] if successful, i.e. library has been created. 

[HTTP400 - This book already exists in this library] if a book with the same Title, Author and ISBN is already in the Library

[HTTP403 - User <Authenticated UserId:UUID> is not authorized for <LibraryId:UUID>] if requested by a non-Admin user send

### Removing Books
POST to `/libraries/<libraryId:UUID>/books/remove/` with body

    {
    	"Title": "<Book title:string>",
    	"Author": "<Book author:string>",
    	"Isbn": "<Book isbn:string>",
    }

Returns:

[HTTP200] if successful, i.e. library has been created. 

[HTTP400 - This book is not in this library] if the Library does not contain a Book with the same Title, Author and ISBN

[HTTP403 - Forbidden:User <Authenticated UserId:UUID> is not authorized for <LibraryId:UUID>] if requested by a non-Admin user send

### Link Operations

Listing Library Links

GET to `/libraries/<LibraryId:UUID>/links/` returns:

    {
    	"payload": [{
    		"id": "<LibraryId:UUID>",
    		"name": "<Name of Library:string>"
    	},
    	{
    		"id": "<LibraryId:UUID>",
    		"name": "<Name of Library:string>"
    	}],
    	"code": 200
    }

### Listing Sent Link Requests

GET to `/libraries/<LibraryId:UUID>/links/sent/` returns:

    {
    	"payload": [{   
    		"id": "<LibraryId:UUID>",
    		"name": "<Name of Library:string>"
    	},
    	{
    		"id": "<LibraryId:UUID>",
    		"name": "<Name of Library:string>"
    	}],
    	"code": 200
    }

### Listing Received Link Requests

GET to `/libraries/<LibraryId:UUID>/links/received/` returns:

    {
    	"payload": [{
    		"id": "<LibraryId:UUID>",
    		"name": "<Name of Library:string>"
    	},
    	{
    		"id": "<LibraryId:UUID>",
    		"name": "<Name of Library:string>"
    	}],
    	"code": 200
    }

### Requesting Library Links

POST to `/libraries/<LibraryId:UUID>/links/request/`

    {
    	"TargetLibraryId": "<LibraryId:UUID>",
    }    

Returns:

[HTTP200] if successful

[HTTP400 - A link request for these libraries already exists] if a Link Request has already been sent to the Target Library from the authenticated User's Library

[HTTP400 - This library is already linked to the specified library] if the two Libraries are already Linked

[HTTP400 - You can't connect to yourself] if a Library Sends a Link Request to Itself

[HTTP404 - Not Found] if the Target Library does not exist

[HTTP403 - User <Authenticated UserId:UUID> is not authorized for <LibraryId:UUID>] if requested by a non-Admin user send

### Accepting Library Links
POST to `/libraries/<LibraryId:UUID>/links/accept/`

    {
    	"RequestingLibraryId": "<LibraryId:UUID>",
    }

Returns:

[HTTP200] if successful

[HTTP400 - This library did not receive a link request from the specified library] if a Link Request has already been sent to the Target Library from the authenticated User's Library

[HTTP400 - This library is already linked to the specified library] if the two Libraries are already Linked

[HTTP403 - User <Authenticated UserId:UUID> is not authorized for <LibraryId:UUID>] if requested by a non-Admin user send

### Searching for Books

Author and Title fields are searched.

Only Libraries to which you are connected are searched

GET to `/books/<search term:string>/`

Returns BookSearchResult as above.