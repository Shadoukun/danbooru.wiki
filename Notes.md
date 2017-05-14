### Incorrect Post Count In Autocompletion
>The post count autocomplete uses for tags is often incorrect as a result of autocomplete.js using localStorage for post counts. the total used by autocomplete is cached client-side by the browser. If the conditions for updating the count aren't met, the post count for a tag can be wrong, even though the db post count is correct.  
>(autocomplete.js:231)
>
>Function to prune local storage is at autocomplete.js:25



### 5/11/2017 Post Versions Index: "undefined method" After Expunging Post
> Expunging two posts caused an undefined method error when opening /post_versions. Error resolved after manually deleting the post version records for these posts from the archives db.  
>  
> Not sure if this will always happen after expunging posts.

### Incorrect DB Post Count
> DB post count seems to occasionally stop updating after changes are made. It seems to be an issue with memcached. Restarting memcached fixes the problem.
>
> This could also be why the page count for searches is wrong after tags are removed from a large number of images.
>
> Maybe set memcached to periodically clear itself?