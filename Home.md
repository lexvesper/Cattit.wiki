### Cattit Schema! (Nya)


## Comments
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| ID      | integer | not null, primary key |
| parent_id      | integer      |   optional, indexed |
| post_id | integer      |    not null, indexed |

## Post
| Column Name       | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| ID      | integer | not null, primary key |
| author_id      | integer      |   not null, indexed |
| subcattit_id | integer      |    not null, indexed |


