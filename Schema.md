
## Comments
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| ID      | integer | not null, primary key |
| parent_id      | integer      |   optional, indexed |
| post_id | integer      |    not null, indexed |
| body | text      |    not null |
| author_id | integer      |    not null, indexed |
| created_at | datetime      |    not null |
| updated_at | datetime      |    not null |

## Post
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| ID      | integer | not null, indexed, primary key, unique to subcattit_id |
| author_id      | integer      |   not null, indexed |
| subcattit_id | integer      |    not null, indexed |
| title | string      |    not null |
| body | text      |    not null |
| created_at | datetime      |    not null |
| updated_at | datetime      |    not null |

## User
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| ID      | integer | not null, indexed, primary key |
| username      | string      |   not null, indexed, unique |
| email      | string      |   not null, unique |
| password_digest | string      |    not null |
| session_token | string      |  not null |
| subbed_cattits | integer      |    n/a  |
| subbed_profiles | integer      |    n/a  |

## Profile
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| ID      | integer | not null, indexed, primary key |
| user_id      | integer      |   not null, unique |
| description      | string      |   n/a |
| profile_img_link      | string      |   n/a |
| subscriber_ids | integer      |  n/a |

## Subcattit
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| ID      | integer | not null, indexed, primary key |
| name | string | not null, unique
| moderator_id      | integer, array: true      |   not null, unique |
| description      | string      |   n/a |
| subscriber_ids | integer, array: true     |  n/a |
| num_subscribers | integer      | not null, default: 0 |

## Cattit_Feed
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| user_id | integer | not null, unique |
| subbed_users      | references      |   indexed, foreign_key |
| subbed_subCattits      | references      |  indexed, foreign_key |

## Voting
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| user_id | integer | not null, unique |
| subbed_users      | references      |   indexed, foreign_key |
| subbed_subCattits      | references      |  indexed, foreign_key |



