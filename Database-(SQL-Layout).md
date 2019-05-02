Chosen database: SQLite / MongoDB

# Tables:

## Users
* user_id
* user_name
* user_email
* user_password
* user_online (whether user is logged in or not)

## Profile
* profile_id
* profile_likes
* profile_dislikes
* user_id (to display their name)
* groupList_id (to display the groups they are in)

## Posts
* post_id
* post_likes
* post_dislikes
* post_content
* user_id (author of the post)

## Group
* group_id
* group_name
* group_population (how many people in that group)
* group_description


