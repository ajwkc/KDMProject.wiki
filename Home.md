Welcome to the KDMProject wiki!

# Video Summarization

This project essentially produces a pie chart summarizing the contents of a submitted video. The pie chart contains the top 10 topics within the video, and their percentage of screen time.

![](https://github.com/ajwkc/KDMProject/blob/master/media/01.png)

The project may be ran with the command

`python main.py -p'

where `-p` is the path to the video hosted in a Google storage bucket.

![](https://github.com/ajwkc/KDMProject/blob/master/media/03.png)

Here is a sample of the JSON returned by Google's Video Intelligence API.

![](https://github.com/ajwkc/KDMProject/blob/master/media/02.png)

After about a minute of processing, a JSON containing summary data is returned, parsed, and packaged into a pie chart:

![](https://github.com/ajwkc/KDMProject/blob/master/media/04.png)

At this point, our project is limited to videos that are already uploaded into our Google data bucket. We hope for future iterations to allow users to upload their own videos, or use a video URL instead.

![](https://github.com/ajwkc/KDMProject/blob/master/media/05.png)

Thanks for checking out our project. Peace!