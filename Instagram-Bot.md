# Instagram Bot
How this bot works?

***


First and foremost you have to know version of a browser that you are working with. In my case it's a Chrome browser with a following driver. You may watch documentation for selenium library for better understanding.
Driver have to be in your root project, it's important, also I currently work on Mac, so I have to provide full path to the driver this way
`webdriver.Chrome(executable_path='...')`, where `'...'` it's my path to where my driver is. On Windows I don't have to provide full path.

My bot have one main class called `InstagramBot` and have following methods:
- `__init__()`;
- `like_photos()`;
- `get_number_of_followings()`;
- `get_number_of_followers()`;
- `get_my_followers()`;
- `non_followers()`;
- `copy_unfollow()`;
- `split_users_into_files()`;

Let's look at this methods in details:

`__init__()` method gets initial _Instagram_ page and asks you to enter your login and password, then sends those to authorization page.
You may don't want to enter every time login and password, so you can replace these `input()` methods in `user_Data.py` file by simply typing your actual login and password , but I did this for more safety. 

Next we have `like_photos()` method. This method simply scrolls through the whole page of a target user and put _likes_ in every photo. I wrote additional commentaries in my code to get things more clearer.

Methods `get_number_of_followings()` and `get_number_of_followers()` work in bundle with methods like `get_my_followers()` and `non_followers()` but you can use them for your purposes if you want to. So `get_number_of_followings()` method returns number of subscriptions and `get_number_of_followers()` returns number of subscriptions.

`get_my_followers()` method scrolls through your subscribes and put them into a file called **_my_Subscribes.txt_** . You can name file whatever you like.

Next we have the most interesting method called `non_followers()`. This method analyse your subscribes and your subscriptions and based on that unfollow users who are not following you back. In this method you can write in an exception list users from whom you do not want to unfollow. Next we try to open a file that had been created from the method `get_my_followers()` and then we open list of our subscriptions. So, if the user exist in **_my_Subscribes.txt_** and exist in our subscriptions list, then this user is following us mutually and so we skip him/her and do not unfollow this user. So this way we proceed further. Of course if we defined our exceptions then we skip these users to even if they are not follow us back. Those from whom we are unfollow we put in another file called **_those_who_dont_follow_me_back.txt_**. Of course you can name file whatever you want. And it's very important you can specify number of people than you want to unfollow. Again I provided my code with commentaries.

❗️Important note❗️ You have to call `get_my_followers()` method first, and then `non_followers()`

Finally we have to methods `copy_unfollow()` and `split_users_into_files()`. These methods are optional. `split_users_into_files()` method opens **_those_who_dont_follow_me_back.txt_** if the file exist and copy all the users that we unfollow. Next, in `copy_unfollow()` we open file, that exist in other directory and copy all the users from local file **_those_who_dont_follow_me_back.txt_** and then delete this file locally so we have one file with the people that we unfollow.

⬆️⬆️⬆️
Here the logic is following:

We have in our desktop or in other place, directory with two files, one with our subscribers and the other with those who we are unfollowed, in other words with those who don't follow us back. The first file we can obtain from our method `get_my_followers()` the second one we have to create manually. This file _unfollow.txt_ will be empty file, where our bot will write users from whom we unsubscribed. One file **_those_who_dont_follow_me_back.txt_** will be local, in other words will be in our PyCharm, or whatever IDE you working on, and the other will be in our directory, for example in our desktop. 
↪️ We first create local file **_those_who_dont_follow_me_back.txt_**, we open this file, copy all users from this file, closing this file, then we go to our directory in our desktop (this could be whatever directory you like) where our empty file stores (empty file that we had to create manually), open this empty file, then copy all the users from our local **_those_who_dont_follow_me_back.txt_* file to this empty file, then we delete **_those_who_dont_follow_me_back.txt_* file local, so we have only one file with the list of all users
that we unfollowed.


***

I provided few helper methods to this project.

- `number_of_my_followers.py` to know exact number of my subscribes;
- `number_of_people_I_have_unsubscribed_from.py`;
- `who_unsubscribed_from_me.py` in this method you have to two files, one that you will obtain from `get_my_followers()` method first, then already existing file in your directory where the unfollow file stores. You have grab this file from the directory where your file is, and put this file to your local IDE project to compare those two;


_For more additional information check commentaries to my code or contact me directly_


