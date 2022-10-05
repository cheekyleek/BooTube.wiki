```/```
+ ```Top NavBar```

  + LeftNav button
  + Home button
  + Search bar
  + Upload button
  + LinkedIn button
  + Github button
  + User icon / Log In button


+ ```Left NavBar```

  + Home button
  + Explore button
  + Subscriptions button
  + User Library button

+ ```Left PopOutNavBar```

  + same as Left NavBar plus:
    + ```SubscriptionsIndex```
    + Settings button
    + Report History button
    + Help button
    + Send feedback button

+ ```Main```

  + ```VideoIndex```
    + ```VideoIndexItem```

```/search?q=:searchTerm```
  + ```VideoIndexItem```s filtered based on searchTerm

```/library/likedvideos```
  + ```VideoIndexItem```s filtered based on feelings of type like

```/library/subscriptions```
  + ```userIndex```

```/watch/:videoId```
  + ```VideoPlayer```
  + ```VideoDetails```
    + ```VideoDetailHeading``` (title, viewcount, upload date)
    + ```VideoDetailActions``` (spooky, silly, share, flag)
    + ```UserDetails``` (icon, username, subscribers, subscribe button)
    + ```VideoDetailDescription``` (body, show more / less button)
  + ```CommentForm``` (icon, input, cancel, comment)
  + ```CommentIndex```
    + ```CommentIndexItem``` (icon, username, date, body, likes, reply button)
  + ```RecommendedIndex```
    + ```RecommendedIndexItem``` (thumbnail, title, username, views, upload date)

```/channel/:username```
  + User channel image
  + ```UserDetail```
  + Menu (home, uploaded videos, about)
  + ```VideoIndex```
    + ```VideoIndexItem```

```/signin``` (exact)
  + ```SessionForm```

```/signup``` (exact)
  + ```AccountForm```

```/account/edit```
  + ```AccountForm```

```/account``` (redirects to current user channel)

```/home``` (redirects to root)