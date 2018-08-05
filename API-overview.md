## Contents

- [Notes](#notes)
- [Methods](#methods)
  - [Announcements](#announcements)
  - [Categories](#categories)
  - [Files](#files)
- [Entities](#entities)
  - [Announcement](#announcement)
  - [Category](#category)
  - [File](#file)


## Notes
Methods except `GET` returns status codes:
- 200 on success
- 404 on not found error
- 401 on authentication error
- 500 on method error



## Methods

### Announcements

**Note:** Announcements that are not public needs authentication
#### Fetching an Announcement:

    GET /announcements/:id

Returns an [Announcement](#announcement).

#### Fetching all Announcements:

    GET /announcements

Returns an array of all the [Announcements](#announcement).

#### Fetching public announcements for rss:

    GET /announcements/feed/:type/:categoryIDs

| Field             | Description                                                         | Required   |
| ----------------- | ------------------------------------------------------------------- | ---------- |
| `type`          | The format of the response.Valid values: `json`,`rss`,`atom`          | yes        |
| `categoryIDs`        |The categories of the announcements,seperated by comma       | no        |

> **Note:** If categories IDs are not public then you need authentication.


#### Fetching public announcements:

    GET /announcements/public

Returns an array of all public [Announcements](#announcement).

#### Insert new announcement: 

    POST /announcements

Form data:

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `title` | The title of the announcement in Greek                             | yes        |
| `titleEn`         | The title of the announcement in English                                      | yes        |
| `text`       | The content of the announcement in Greek      | yes        |
| `textEn`       | The content of the announcement in English | yes        |
| `about`       | The id of the category that belongs                                      | yes        |
| `publisher` | The info of the publisher     | no        |
| `uploads` | The files uploaded to the announcement     | no        |

> **Note:** Only professors can access this.

#### Update an announcement:

    PATCH /announcements/:id

Form data:

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `title` | The title of the announcement in Greek                             | yes        |
| `titleEn`         | The title of the announcement in English                                      | no        |
| `text`       | The content of the announcement in Greek      | no        |
| `textEn`       | The content of the announcement in English | no        |
| `about`       | The id of the category that belongs                                      | no        |
| `publisher` | The info of the publisher     | no        |
| `uploadsEdit` | The files uploaded to the announcement     | no        |

> **Note:** Only the creator of the announcement can edit the announcement.

#### Delete an announcement:

    DELETE /announcements/:id

> **Note:** Only the creator of the announcement can delete the announcement.

### Categories

**Note:** Categories that are not public needs authentication

#### Fetching all categories:

    GET /categories/

Returns an array of all [Categories](#category).

#### Fetching all public categories:

    GET /categories/public

Returns an array of all public [Categories](#category).

#### Fetching all categories registration info:

    GET /categories/isRegistered

Returns all the categories`id with a boolean attribute that represents if registered.  
> **Note:** Only authenticated users can access this


#### Update registration to categories:

    PUT /categories/register

Form data:

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `categoriesRegistered` | An array of categories`id that are registered                          | yes        |
| `categoriesNotRegistered` | An array of categories`id that are not registered                            | yes        |

#### Insert new category: 

    POST /categories

Form data:

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `CategoryTitle` | The title of the category                             | yes        |
| `publicCategory`         | A boolean that represents if category is public                                     | yes        |
| `wid`       | The content of the announcement in Greek      | no        |

> **Note:** Only professors can access this.

#### Update a category: 

    POST /categories/:id

Form data:

| Field          | Description                                                       | Required   |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `CategoryTitle` | The title of the category                             | yes        |
| `publicCategory`         | A boolean that represents if category is public                                     | yes        |
| `wid`       | The content of the announcement in Greek      | no        |

> **Note:** Only the creator of the category can update the category.

#### Delete a category:

    DELETE /categories/:id

> **Note:** Only the creator of the cateogry can delete the category.

### Files

**Note:** Files that are not public needs authentication

#### Download a file:

    GET /files/:fileId

Returns the [File](#file) data.

#### Download all files attatched to announcement:

    GET /files/:announcementId/downloadAll

Returns a zip of [Files](#file).

#### View a file:

    GET /files/:fileId/view

Returns the [File](#file) data.

#### Delete a file:

    DELETE /files/:fileId

> **Note:** Only the owner of the announcement can delete the file.

## Entities


### Announcement

| Attribute                | Description                                                                        
| ------------------------ | ---------------------------------------------------------------------------------- 
| `_id`                     | The ID of the announcement                                                              
| `_about`               | The id of the category that belongs                                                        
| `titleEn`                   | The title of the announcement in English              
| `title`           | The title of the announcement in Greek                                                       
| `textEn`                 | The content of the announcement in English
| `publisher`             | The info of the publisher                                                  
| `date`        | The date that the announcement has been created                                          
| `attachments`        | An array of [Files](#file)`id attatched to the announcement                            

### Category

| Attribute                | Description                                                                        
| ------------------------ | ---------------------------------------------------------------------------------- 
| `_id`                     | The ID of the category                                                              
| `name`               | The name of the category in Greek                                                       
| `nameEn`                   | The name of the category in English                 
| `public`           | Represents if the category is public                                                       

### File

| Attribute                | Description                                                                        
| ------------------------ | ---------------------------------------------------------------------------------- 
| `_id`                     | The ID of the file                                                              
| `name`               | The name of file                                                      
| `contentType`                   | The mimetype of the file                 
| `data`           | The content of the file                                                      
| `_announcement`           | The id of the announcement that the file is attatched to                                                     

