## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

### TO-DO: There is a way to configure Zeus slots so you don't even need to be an admin in order to use Zeus - this makes it much easier and less error-prone to work with.  If you've reached this page and are interested in doing this, message me and I'll write an article for it.

By default, Zeus access is only for admins who log in with a password.  If you don't have an admin password, you will need to vote yourself as admin.  These facts don't mix.  Here's how to fix this:

## Allowing Zeus for voted admins.

1. Go to the map screen (press `M`) and look for your logic objects.  You will find two large hexagonal 'eye' icons.  

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Zeus-as-voted-admin/zv-map.jpg)

Do this for each of them:

2. Double-click on the hexagon to open up its Attributes page.  Go to the `Owner` box and type this into it:
```
#adminVoted
```

![](https://github.com/Bubbus/CA-Missionmaking-Wiki/raw/master/Zeus-as-voted-admin/zv-voted.jpg)