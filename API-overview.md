## Contents

 [Notes](#notes)
- [Methods](#methods)
  - [Announcements](#Announcements)
- [Entities](#entities)
  - [Announcement](#Announcement)


## Notes
Some notes here


## Methods

### Announcements
#### Fetching an Announcement:

    GET /announcements/:id

Returns an [Announcement](#Announcement).


## Entities


### Announcement

| Attribute                | Description                                                                        | Nullable |
| ------------------------ | ---------------------------------------------------------------------------------- | -------- |
| `id`                     | The ID of the account                                                              | no       |
| `username`               | The username of the account                                                        | no       |
| `acct`                   | Equals `username` for local users, includes `@domain` for remote ones              | no       |
| `display_name`           | The account's display name                                                         | no       |
| `locked`                 | Boolean for when the account cannot be followed without waiting for approval first | no       |
| `created_at`             | The time the account was created                                                   | no       |
| `followers_count`        | The number of followers for the account                                            | no       |
| `following_count`        | The number of accounts the given account is following                              | no       |
| `statuses_count`         | The number of statuses the account has made                                        | no       |
| `note`                   | Biography of user                                                                  | no       |
| `url`                    | URL of the user's profile page (can be remote)                                     | no       |
| `avatar`                 | URL to the avatar image                                                            | no       |
| `avatar_static`          | URL to the avatar static image (gif)                                               | no       |
| `header`                 | URL to the header image                                                            | no       |
| `header_static`          | URL to the header static image (gif)                                               | no       |
| `moved`                  | If the owner decided to switch accounts, new account is in this attribute          | yes      |
| `fields`                 | Array of profile metadata field, each element has 'name' and 'value'               | yes      |
| `bot`                    | Boolean to indicate that the account performs automated actions                    | yes      |
