## Contents

- [Notes](#notes)
- [Methods](#methods)
  - [Announcements](#announcements)
- [Entities](#entities)
  - [Announcement](#announcement)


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

> **Note:** Only professors can access this and can edit only if he is the owner of the announcement

#### Delete an announcement:

    DELETE /announcements/:id

> **Note:** Only professors can access this and can delete only if he is the owner of the announcement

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
| `attachments`        | The files attatched to the announcement                            
