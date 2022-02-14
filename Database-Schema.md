# Database Schema

## `Users`

| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| username | string | not null, | 
| email  | string | not null |
| passwordHash  | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`

## `Questions`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| content | string | not null | 
| topicId  | integer | not null, foreign key |
| userId  | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `topicId` references `Topics` table
* `userId` references `Users` table

## `Answers`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| content | string | not null | 
| questionId  | integer | not null, foreign key |
| userId  | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `questionId` references `Questions` table
* `userId` references `Users` table

## `Topics`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| name | string | not null | 
| created_at | datetime | not null |
| updated_at | datetime | not null |


## `Comments`
| column name  | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| content | string | not null | 
| userId  | integer | not null, foreign key |
| answerId  | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `userId` references `Answers` table
* `answerId` references `Users` table
