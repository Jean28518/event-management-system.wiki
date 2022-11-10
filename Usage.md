# How to add a 'Current running' iframe to your website (EMS Live Board)
![2022-11-10_21-06](https://user-images.githubusercontent.com/39700889/201195382-18ace3f3-8fc1-4131-8ab9-bd0a5c94146a.png)

Make sure in your .env file your timezone is correctly defined. (Rebuild the docker image after changing.)
EMS looks for a lecture for which the current time is between the scheduled presentation start and and the scheduled presentation end (scheduled presentation start + scheduled presentation length).

Insert this html code into your site:

```html
<iframe src="https://your.ems.com/events/1/current_running/2/" style="height:500px;"></iframe> 
```

The first number in the link is the id of the event. You can find the id of your event in the first column of your event overview.
The second number is the id of the room. You can find the id of your room in the first column of your room overview.

You can define a custom height if you want.

**Attention:** Only if currently a lecture is running, the site outputs some content. Otherwise it outputs a plain html page. It is recommended to place this to the end of your page.

