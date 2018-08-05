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
