# Users
| Column Name   | data type     |  details       |
| ------------- | ------------- | -------------  |    
| id            | integer       |  not null, primary key  |
| fullName     | string        |  not null,  |
| username      | string        |  not null, unique |
| email         | string        |  not null, unique |
| hashedPassword      | string        |  not null  |
| created_at    | datetime      |  not null  |
| updated_at    | datetime      |  not null  |

# Stories
| Column Name   | data type     |  details       |
| ------------- | ------------- | -------------  |    
| id            | integer       |  not null, primary key  |
| title         | string        |  not null,  |
| content       | string        |  not null |
| userId        | integer       |  not null, foreign key |
| created_at    | datetime      |  not null  |
| updated_at    | datetime      |  not null  |

* ```userId``` references Users table

# Comments
| Column Name   | data type     |  details       |
| ------------- | ------------- | -------------  |    
| id            | integer       |  not null, primary key  |
| content       | string        |  not null |
| userId        | integer       |  not null, foreign key |
| storyId       | integer       |  not null, foreign key |
| created_at    | datetime      |  not null  |
| updated_at    | datetime      |  not null  |

* ```userId``` references Users table
* ```storyId``` references Stories table

# Likes
| Column Name   | data type     |  details       |
| ------------- | ------------- | -------------  |    
| id            | integer       |  not null, primary key  |
| userId        | integer       |  not null, foreign key |
| storyId       | integer       |  not null, foreign key |
| created_at    | datetime      |  not null  |
| updated_at    | datetime      |  not null  |

* ```userId``` references Users table
* ```storyId``` references Stories table
