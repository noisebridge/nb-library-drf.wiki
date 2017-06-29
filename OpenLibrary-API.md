## OpenLibrary API



[OpenLibrary JSON API Documentation](https://openlibrary.org/dev/docs/json_api)

[OpenLibrary Source Code](https://github.com/internetarchive/openlibrary)

[Reference from library-org nb flask app](https://github.com/robbintt/library-org/blob/master/controller.py#L91)

```curl https://openlibrary.org/api/books?bibkeys=OLID:OL7581350M&jscmd=details&format=json```

BUT: I found this URL on the website and it has subjects: https://openlibrary.org/books/OL1270541M.json

### I think we need to figure out what the heck library-org flask app is doing, ask openlibrary if there have been api changes, and also test against a few OLIDs for known books


### Two Possible JSON endpoints

The jscmd=details gives more info

```https://openlibrary.org/api/books?bibkeys=OLID:OL7401880M&jscmd=details&format=json```

This one seems to have subject and more typical stuff
So maybe we need to use this now?  I need to find out.

```https://openlibrary.org/books/OL7401880M.json```