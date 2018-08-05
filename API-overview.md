## Contents

 [Notes](#notes)
- [Methods](#methods)
  - [Announcements](#announcements)
- [Entities](#entities)
  - [Announcement](#announcement)


## Notes
Some notes here,maybe about the format of the query


## Methods

### Announcements
#### Fetching an Announcement:

    GET /announcements/:id

Returns an [Announcement](#announcement).

#### Fetching all Announcements:

    GET /announcements

Returns all the [Announcements](#announcement) in an array.

#### Fetching public Announcements:

    GET /announcements/public

Returns public [Announcements](#announcement) in an array.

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
