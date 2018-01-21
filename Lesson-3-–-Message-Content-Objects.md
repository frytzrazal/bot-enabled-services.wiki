There are multiple unstructured content types that your bot can use to interact with your users.

## The _Text Object_

The **Text Object** allows you to send plain text messages to your users and is limited to only **640 characters**.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/text-message) for more details.

### Setting up a _Text Object_

1. Go to the **Rules** page of the chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/23.png]]

2. Use the following example code to set up the _Text Object_ item bot behavior

    ```xml
    <viewExampleText>
        <bot>
            <msg>This is your example text!</msg>
            <msg>One message text corresponds to one message bubble...</msg>
            <msg>You can choose to have multiple message text as you need...</msg>
            <msg>Or you can choose to have multiple lines in one message text...
    next line...
    next line...
    </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageContentTypes</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleText>
    ```

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/24.png]]

### Reminders

- Text must be **UTF-8**
- You cannot use a text object and an attachment object together. Please see [Send API Reference](https://developers.facebook.com/docs/messenger-platform/send-api-reference#message) document.

### Fields

| Field Name | Description | Required |
|--|--|--|
| `msg` | Message text | Y |

## Audio Attachment

The **Audio Attachment** allows you to send audio messages to your users via uploads or a URL. See the [Official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/audio-attachment) for more details.

### Setting up an _Audio Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/25.png]]

2. Use the following Example code to set up the _Audio Attachment_ item bot behavior

    ```xml
    <viewExampleAudio>
        <bot>
            <msg>Here's an example of an audio. Once it's loaded, click the play button
    to start the audio.
    </msg>
            <msg>
                <attachment>
                    <type>audio</type>
                    <payload>
                        <url>http://www.noiseaddicts.com/samples_1w72b820/4353.mp3</url>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageContentTypes</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleAudio>
    ```

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/26.png]]

### Fields

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to audio for `audio` files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the audio file that is returned by the `payload` | Y |


##  Image Attachment

The **Image Attachment** allows you to send images to your users via uploads or a URL. The following image formats are supported:
- jpg
- png
- gif

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/image-attachment) for more details.

### Setting up an _Image Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/27.png]]

2. Use the following example code to set up the _Image Attachment_ item bot behavior

    ```xml
    <viewExampleImage>
        <bot>
            <msg>Here's an example of an Image file. File types supported are jpg, png,
    and gifs
    </msg>
            <msg>
                <attachment>
                    <type>image</type>
                    <payload>
                        <url>https://media.giphy.com/media/wbcMnfHqOJX9K/giphy.gif</url>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageContentTypes</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleImage>
    ```

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/28.png]]

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to `image` for image files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the image file that is returned by the `payload` | Y |


## Video Attachment

The **Video Attachment** allows you to send videos your users via uploads or a URL.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/video-attachment) for more details.

### Setting up a _Video Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/29.png]]

2. Use the following Example code to set up the _Video Attachment_ item bot behavior

    ```xml
    <viewExampleVideo>
        <bot>
            <msg>Here's an example of a Video file. Once loaded, click the play button to
    start the video.
    </msg>
            <msg>
                <attachment>
                    <type>video</type>
                    <payload>
                        <url>http://techslides.com/demos/sample-videos/small.mp4</url>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageContentTypes</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleVideo>
    ```

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/30.png]]

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to `video` for video files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the image file that is returned by the `payload` | Y |

## File Attachment

The **File Attachment** allows you to send files your users via uploads or a URL.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/file-attachment) for more details.

### Setting up a _File Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/31.png]]

2. Use the following example code to set up the _File Attachment_ item bot behavior

    ```xml
    <viewExampleFile>
        <bot>
            <msg>Here's an example of a file.
    </msg>
            <msg>
                <attachment>
                    <type>file</type>
                    <payload>
                        <url>https://drive.google.com/open?id=0B24UWmhTEQjNUTFvdlNqYUo1Mk0</url>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageContentTypes</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleFile>
    ```

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/32.png]]

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to `file` for files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the image file that is returned by the `payload` | Y |