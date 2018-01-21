To start building your own Bot, follow the lessons below:

* [Lesson 1 – Setting up the _Greeting Text_ and the _Get Started Button_](#lesson1)
* [Lesson 2 – Setting up the _Persistent Menu_](#lesson2)
* [Lesson 3 – _Message Content_ Objects](#lesson3)
* [Lesson 4 – _Message Template_ Objects](#lesson4)
* [Lesson 5 – Other Features of BES Platform](#lesson5)

<br>

## <a id="lesson1"></a>Lesson 1 – Setting up the _Greeting Text_ and the _Get Started Button_

### The _Greeting Text_ Object
The **Greeting Text** is used for communicating your bot’s functionality to your end-user, and is only shown the first time the user interacts with the Page on Messenger. If the greeting text is not set, the standard greeting set or the page description will be shown. The greeting text can also be personalized with the User’s name. 

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/messenger-profile/greeting-text) for more details.

#### Setting the Greeting Text
1. Login to your BES Platform account, and click the **Settings** button of the Chatbot you like to setup:

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/8.png]]

2. Use the following example code to setup the standard _Greeting Text_:

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <settings>
        <greeting>
            <locale>default</locale>
            <text>Hello Bes! Welcome to your Chatbot creation tutorial!</text>
        </greeting>
        <greeting>
            <locale>en_US</locale>
            <text>Hello Bes! Welcome to your Chatbot creation tutorial!</text>
        </greeting>
    </settings>
    ```
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/9.png]]

3. The _Greeting Text_ can be personalized using the person's name by using the following strings:  
`[[firstname]]`, `[[lastname]]`, `[[fullname]]`

    Example code using a personalized _Greeting Text_

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <settings>
        <greeting>
            <locale>default</locale>
            <text>Hello [[firstname]]! Welcome to your Chatbot creation tutorial!</text>
        </greeting>
        <greeting>
            <locale>en_US</locale>
            <text>Hello [[firstname]]! Welcome to your Chatbot creation tutorial!!</text>
        </greeting>
    </settings>
    ```

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `locale` | The _Greeting Text_ can be customized depending on the user locale. See complete list of supported locales. | Y |
| `text` | The _Greeting Text_ for the specific locale <br><br> `text` must be UTF-8 and has a 160 character limit. | Y |

### The _Get Started Button_ Object
The welcome screen normally includes a personalized message providing information of your bots capabilities, as well as the Get Started button. The **Get Started** button resolves the issue of users not knowing how to start a conversation with your bot. 

#### Setting a _Get Started Button_

1. Login to your BES Platform account, and click the **Settings** button of the chatbot you like to setup:

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/10.png]]

2. Use the following Example code to setup _Get Started_ button

    ```xml
    <?xml version = '1.0' encoding = 'UTF-8'?>
    <settings>
        <get_started>
            <payload>Get Started</payload>
        </get_started>
    </settings>
    ```

3. Go to the **Rules** page of the Chatbot you would like to setup:

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/11.png]]

4. Use the following Example code to setup the Get Started bot behavior

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <rules>
        <start>
            <bot>
                <msg>
                    <attachment>
                        <type>template</type>
                        <payload>
                            <template_type>generic</template_type>
                            <elements>
                                <title>Hey, [[firstname]]! Welcome to your BES Platform Tutorial.</title>
                                <subtitle>We'll show you how easy it is to design, build, and deploy your chatbot!</subtitle>
                                <image_url>http://i.imgur.com/o5F5Uq1.png</image_url>
                                <buttons>
                                    <type>POSTBACK</type>
                                    <title>Teach Me!</title>
                                    <payload>teachMe</payload>
                                </buttons>
                            </elements>
                        </payload>
                    </attachment>
                </msg>
                <quick_replies>
                    <title>About BES</title>
                    <payload>aboutBES</payload>
                </quick_replies>
                <quick_replies>
                    <title>Contact Us</title>
                    <payload>contactUs</payload>
                </quick_replies>
            </bot>
            <human>
                <msg>Get Started</msg>
                <goto>start</goto>
            </human>
        </start>
    </rules>
    ```

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/12.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/13.png]]

#### Reminders

- The welcome screen is only shown **the first time** the user interacts with the Page on Messenger. 
- Only admins, developers, and testers of the app can see it when the app is in **development mode**.
- You must set a Get Started button if you also wish to use [persistent menu](https://developers.facebook.com/docs/messenger-platform/reference/messenger-profile-api/persistent-menu).

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `payload` | The text that will be sent to your Main Program to trigger the conversation with your user<br><br> `payload` is limited to 1000 characters | Y |

<br>

## <a id="lesson2"></a>Lesson 2 – Setting up the _Persistent Menu_

### The _Persistent Menu_ Object

The **Persistent Menu** allows end-users direct access to you bot’s top-level features and flow, this menu is constantly available at the lower part of the Messenger screen. A Persistent Menu can only be used when a **Get Started Button** is set up. 

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/messenger-profile/persistent-menu) for more details.

#### Setting a _Persistent Menu_

1. Login to your BES Platform account, and click the **Settings button** of the Chatbot you like to set up:

2. Use the following Example code to setup a Persistent Menu:

    ```xml
    <?xml version = '1.0' encoding = 'UTF-8'?>
    <settings>
        <get_started>
            <payload>Get Started</payload>
        </get_started>
        <greeting>
            <locale>default</locale>
            <text>Hello Bes! Welcome to your Chatbot creation tutorial!</text>
        </greeting>
        <greeting>
            <locale>en_US </locale>
            <text>Hello Bes! Welcome to your Chatbot creation tutorial!!</text>
        </greeting>
        <persistent_menu>
            <locale>default</locale>
            <composer_input_disabled>false</composer_input_disabled>
            <call_to_actions>
                <title>View Lessons</title>
                <type>postback</type>
                <payload>teachMe</payload>
            </call_to_actions>
            <call_to_actions>
                <title>Contact Us</title>
                <type>postback</type>
                <payload>contactUs</payload>
            </call_to_actions>
        </persistent_menu>
    </settings>
    ```
3.  Go to the **Rules** page of the Chatbot you would like to set up

4. Use the following Example code to setup the **Persistent Menu > View Lessons** item bot behavior

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <teachMe>
        <bot>
            <msg>What topic do you want to learn today, [[ firstname ]]?</msg>
            <msg>
                <attachment>
                    <type>template </type>
                    <payload>
                        <template_type>list </template_type>
                        <top_element_style>compact </top_element_style>
                        <elements>
                            <title>Lesson 1: Get Started Button and Greetings Text</title>
                            <buttons>
                                <type>postback</type>
                                <title>Start now</title>
                                <payload>startGetStartedButton</payload>
                            </buttons>
                        </elements>
                        <elements>
                            <title>Lesson 2: Persistent Menu</title>
                            <buttons>
                                <type>postback</type>
                                <title>Start now</title>
                                <payload>startPersistentMenu</payload>
                            </buttons>
                        </elements>
                        <elements>
                            <title>Lesson 3: Message Content Types</title>
                            <buttons>
                                <type>postback</type>
                                <title>Start now</title>
                                <payload>startMessageContentTypes</payload>
                            </buttons>
                        </elements>
                        <buttons>
                            <type>postback</type>
                            <title>View More Lessons</title>
                            <payload>viewMoreLessons</payload>
                        </buttons>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back </title>
                <payload>Get Started</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <quick_replies>
                <title>About BES</title>
                <payload>aboutBES</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </teachMe>
    ```

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `locale` | Only menus whose locale matches the user’s locale will Y be displayed. At least one menu item should have a locale value set to default as fall back if none matches the user’s locale.<br><br> See the list of supported locales. | Y |
| `composer_input_disabled` | This determines if users are allowed to interact with your bot via menus, buttons, postbacks, and webviews. | N<br>Defaulted to `false` if not specified. |
| `call_to_actions` | The top-level menu items users are allowed to tap. | If `composer_input_disabled` field is set to `false`, this field must be populated. |

### _Persistent Menu Object_ with _Sub-menu_

The Persistent Menu is limited to having only up to 3 top-level items. You may create sub-menus by setting the `call_to_actions` type to `nested`. Sub-menus are allowed to have up to 5 items. You are allowed up to 3 hierarchical levels of menus.

#### Setting a _Persistent Menu_ with _Sub-menu_

1. Login to your BES Platform account, and click the **Settings** button of the Chatbot you like to set up:

2. Use the following Example code to setup a **Persistent Menu**

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <settings>
        <get_started>
            <payload>Get Started</payload>
        </get_started>
        <greeting>
            <locale>default</locale>
            <text>Hello Bes! Welcome to your Chatbot creation tutorial!</text>
        </greeting>
        <greeting>
            <locale>en_US </locale>
            <text>Hello Bes! Welcome to your Chatbot creation tutorial!!</text>
        </greeting>
        <persistent_menu>
            <locale>default </locale>
            <composer_input_disabled>false </composer_input_disabled>
            <call_to_actions>
                <title>View Lessons </title>
                <type>postback </type>
                <payload>teachMe </payload>
            </call_to_actions>
            <call_to_actions>
                <title>Contact Us </title>
                <type>postback </type>
                <payload>contactUs </payload>
            </call_to_actions>
            <call_to_actions>
                <title>Others </title>
                <type>nested </type>
                <call_to_actions>
                    <title>Restart Chatbot </title>
                    <type>postback </type>
                    <payload>Get Started </payload>
                </call_to_actions>
                <call_to_actions>
                    <title>Powered by BES </title>
                    <type>postback </type>
                    <payload>aboutBES </payload>
                </call_to_actions>
            </call_to_actions>
        </persistent_menu>
    </settings>
    ```

3. Go to the **Rules** page of the Chatbot you would like to set up

4. Use the following Example code to setup the **Persistent Menu > Others > Powered by BES** bot behavior

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `type` | Valid values are `web_url`, `postback`, or `nested` | Y |
| `title` | Button title displayed on the menu. | Y |
| `url` | Refers to the url opened in a mobile browser if a `web_url` button is tapped | Y, if type is `web_url` |
| `payload` | Refers to the data sent back to the bot via webhook if a `postback` button is tapped. | Y, if type is `postback` |
| `call_to_actions` | The list of nested menu items that are available for the user in the expanded menu level | Y, if type is `nested` |

<br>

## <a id="lesson3"></a>Lesson 3 – Message Content Objects

There are multiple unstructured content types that your bot can use to interact with your
users.

### The _Text Object_

The **Text Object** allows you to send plain text messages to your users and is limited to only **640
characters**.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/text-message) for more details.

#### Setting up a _Text Object_

 - Go to the **Rules** page of the chatbot you would like to set up

 - Use the following example code to set up the _Text Object_ item bot behavior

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
#### Reminders

- Text must be **UTF-8**
- You cannot use a text object and an attachment object together. Please see [Send API Reference](https://developers.facebook.com/docs/messenger-platform/send-api-reference#message) document.

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `msg` | Message text | Y |

### Audio Attachment

The **Audio Attachment** allows you to send audio messages to your users via uploads or a URL. See the [Official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/audio-attachment) for more details.

#### Setting up an _Audio Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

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

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to audio for `audio` files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the audio file that is returned by the `payload` | Y |


###  Image Attachment

The **Image Attachment** allows you to send images to your users via uploads or a URL. The following image formats are supported:
- jpg
- png
- gif

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/image-attachment) for more details.

#### Setting up an _Image Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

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

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to `image` for image files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the image file that is returned by the `payload` | Y |


### Video Attachment

The **Video Attachment** allows you to send videos your users via uploads or a URL.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/video-attachment) for more details.

#### Setting up a _Video Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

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

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to `video` for video files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the image file that is returned by the `payload` | Y |

### File Attachment

The **File Attachment** allows you to send files your users via uploads or a URL.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/file-attachment) for more details.

#### Setting up a _File Attachment_

1. Go to the **Rules** page of the Chatbot you would like to set up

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

| Field Name | Description | Required |
|--|--|--|
| `type` | Refers to the attachment type, set to `file` for files | Y |
| `payload` | Refers to the data sent back to the bot | Y |
| `url` | URL of the image file that is returned by the `payload` | Y |

<br>

## <a id="lesson4"></a>Lesson 4 – Message Template Objects

There are multiple structured message template types that your bot can use to interact with your users.

### Button Template

The **Button Template** allows your bot to send text messages together with buttons that can be used to request response from your users.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/button-template) for more details.

#### Setting up a _Button Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

2. Use the following example code to set up the _Button Template_ item bot behavior

    ```xml
    <viewExampleButtonTemplate>
        <bot>
            <msg>Here's an example of a Button Template</msg>
            <msg>
                <attachment>
                    <type>template</type>
                    <payload>
                        <template_type>button</template_type>
                        <text>Each button below corresponds to different actions
    available:
    - Button 1 is simple button that will bring you back to you
    previous option
    - Button 2 is URL button that opens a webpage using the
    in-app web browser
    - Button 3 is a Call button that dials a phone number when
    tapped
    </text>
                        <buttons>
                            <type>postback</type>
                            <title>Button 1</title>
                            <payload>startMessageTemplates</payload>
                        </buttons>
                        <buttons>
                            <type>web_url</type>
                            <title>Button 2</title>
                            <url>http://www.epldt.com/</url>
                            <webview_height_ratio>full</webview_height_ratio>
                        </buttons>
                        <buttons>
                            <type>phone_number</type>
                            <title>Button 3</title>
                            <payload>+639189856478</payload>
                        </buttons>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageTemplates</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleButtonTemplate>
    ```

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `template_type` | Refers to the template type use, set to `button` | Y |
| `text` | Text message that appears on top of the buttons. Must be up to **640 characters** and must be **UTF-8 encoded** | Y |
| `buttons` | Up to 3 buttons that are in `call_to_actions` format | Y |


### Generic Template

The **Generic Template** allows your bot to send items to your users in a horizontal scrollable carousel format. Each item has the following components: 
- image attachment
- text
- button

These items can be tapped by users to provide input to your bot.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/generic-template) for more details.

#### Setting up a _Generic Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

2. Use the following example code to set up the _Generic Template_ item bot behavior

    ```xml
    <viewExampleGenericTemplate>
        <bot>
            <msg>Here's an example of a Generic Template
    </msg>
            <msg>
                <attachment>
                    <type>template</type>
                    <payload>
                        <template_type>generic</template_type>
                        <elements>
                            <title>Item 1</title>
                            <subtitle>Sample item with postback button</subtitle>
                            <image_url>http://i.imgur.com/o5F5Uq1.png
    </image_url>
                            <buttons>
                                <type>POSTBACK</type>
                                <title>Contact Us</title>
                                <payload>contactUs</payload>
                            </buttons>
                        </elements>
                        <elements>
                            <title>Item 2</title>
                            <subtitle>Sample item with URL button</subtitle>
                            <image_url>http://i.imgur.com/o5F5Uq1.png
    </image_url>
                            <buttons>
                                <type>web_url</type>
                                <title>View Website</title>
                                <url>http://www.epldt.com/</url>
                                <webview_height_ratio>full</webview_height_ratio>
                            </buttons>
                        </elements>
                        <elements>
                            <title>Item 3</title>
                            <subtitle>Sample item with Share button</subtitle>
                            <image_url>http://i.imgur.com/o5F5Uq1.png
    </image_url>
                            <buttons>
                                <type>element_share</type>
                            </buttons>
                        </elements>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageTemplates</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleGenericTemplate>
    ```

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `template_type` | Refers to the template type use, set to `generic` | Y | 
| `image_url` | URL of the image file | Y |
| `elements` | The data for each bubble in the message. Up to **10 elements** only | Y |

### List Template

The **List Template** allows your bot to present a set of items in a vertical manner.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/list-template) for more details.

#### Setting up a _List Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

2. Use the following example code to set up the _List Template_ item bot behavior

    ```xml
    <viewExampleListTemplate>
        <bot>
            <msg>Here's an example of a List template</msg>
            <msg>
                <attachment>
                    <type>template</type>
                    <payload>
                        <template_type>list</template_type>
                        <elements>
                            <title>List 1: Element as header list</title>
                            <subtitle>Subtitle for List 1</subtitle>
                            <image_url>http://i.imgur.com/2aN127u.jpg</image_url>
                            <buttons>
                                <type>postback</type>
                                <title>Contact Us</title>
                                <payload>contactUs</payload>
                            </buttons>
                        </elements>
                        <elements>
                            <title>List 2: Element with image</title>
                            <subtitle>Subtitle for List 2</subtitle>
                            <image_url>http://i.imgur.com/ewDSTNx.jpg</image_url>
                            <buttons>
                                <type>postback</type>
                                <title>Contact Us</title>
                                <payload>contactUs</payload>
                            </buttons>
                        </elements>
                        <elements>
                            <title>List 3: Element w/o image</title>
                            <subtitle>Subtitle for List 3</subtitle>
                            <buttons>
                                <type>postback</type>
                                <title>Contact Us</title>
                                <payload>contactUs</payload>
                            </buttons>
                        </elements>
                        <buttons>
                            <type>postback</type>
                            <title>Go Back</title>
                            <payload>startMessageTemplates</payload>
                        </buttons>
                    </payload>
                </attachment>
            </msg>
            <quick_replies>
                <title>Back</title>
                <payload>startMessageTemplates</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleListTemplate>
    ```

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `template_type` | Refers to the template type use, set to `list` | Y | 
| `image_url` | URL of the image file | Y |
| `elements` | The data for each bubble in the message. Up to **4 elements** only | Y |


### Quick Replies

**Quick Replies** allows your bot to present buttons as a way for users to respond to a message. Quick replies can include a text or an image.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/list-template) for more details.

#### Setting up a _List Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

2. Use the following example code to set up the _Quick Reply Object_ item bot behavior

    ```xml
    <quick_replies>
        <title>Back to Menu</title>
        <payload>teachMe</payload>
    </quick_replies>
    <quick_replies>
        <title>Go to Next Lesson</title>
        <payload>startSettingUpHandoff</payload>
    </quick_replies>
    <quick_replies>
        <title>Contact Us</title>
        <payload>contactUs</payload>
    </quick_replies>
    ```

#### Fields

| Field Name | Description | Required |
|--|--|--|
| `payload` | The text that will be sent to your Main Program to trigger the conversation with your user<br><br> `payload` is limited to **1000 characters** | Y |

<br>

## <a id="lesson5"></a>Lesson 5 – Other Features of BES Platform

### Using User Profile information `[[firstname]]`

You may personalize the messages sent by your bot to users by including their **User Profile Information**.

#### Setting up a _User Profile Information_

1. Login to your BES Platform account, and click the **Settings** button of the Chatbot you like to set up

2. Use the following Example code to setup the standard greeting text with _User Profile Information_

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <settings>
        <greeting>
            <locale>default</locale>
            <text>Hello [[firstname]]! Welcome to your Chatbot creation tutorial!</text>
        </greeting>
        <greeting>
            <locale>en_US</locale>
            <text>Hello [[firstname]]! Welcome to your Chatbot creation tutorial!!</text>
        </greeting>
    </settings>
    ```
3. Go to the **Rules** page of the Chatbot you would like to set up

4. Use the following example code to setup the bot behavior with _User Profile Information_

    ```xml
    <viewExampleProfileInfoPlaceholders>
        <bot>
            <msg>You can address your user by his first name, last name, or even full
    name for a more personal chat session.</msg>
            <msg>Full Name: [[name]]
    First Name: [[firstname]]
    Last Name: [[lastname]]
    Examples:
    1. Nice to meet you [[name]]!
    2. Officer [[lastname]]! Sound off!
    3. Hey there, [[firstname]]! Welcome back!
            </msg>
            <msg>You can also load profile pictures!</msg>
            <msg>
                <attachment>
                    <type>image</type>
                    <payload>
                        <url>[[profilepic]]</url>
                    </payload>
                </attachment>
            </msg>
            <msg>Cool picture, [[firstname]]!</msg>
            <quick_replies>
                <title>Back to Menu</title>
                <payload>teachMe</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </viewExampleProfileInfoPlaceholders>
    ```

### Automatically turn on/off your chatbot `<boton><botoff>`

In situations where you what to hand over the controls to Admin users, you can set up rules to trigger the **bot sleep mode**. You can wake up the bot by clicking the bot icon on the Chat Sessions page of the BES platform.

#### Enable/Disable your Chatbot

1. Go to the **Rules** page of the Chatbot you would like to set up

2. Use the following example code to setup the bot behavior with sleep/wake mode

    ```xml
    <viewExampleChatbotAutoSleepMode>
        <bot>
            <msg>Leave your message and our sales representative will attend to you the
    soonest possible time.</msg>
            <botoff>1</botoff>
        </bot>
    </viewExampleChatbotAutoSleepMode>
    ```

### Send notifications from your chatbot `<notif>`

You can also set rules as to when a session should notify Admin users.

#### Chat Session Notification

1. Go to the **Rules** page of the Chatbot you would like to set up

2. Use the following example code to setup the bot behavior with _Session Notification_

    ```xml
    <notifyAdmin>
        <bot>
            <notif>1</notif>
            <quick_replies>
                <title>Back to Menu</title>
                <payload>teachMe</payload>
            </quick_replies>
            <quick_replies>
                <title>Contact Us</title>
                <payload>contactUs</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </notifyAdmin>
    ```

### Send e-mail from your chatbot `<email>`

You can also set up rules to allow your bot to hand-off communication with the user to Admin, i.e. User requests to talk to someone directly instead of talking to a chatbot. In these situations, a user notification is triggered on the dashboard page of the platform as well as sending a separate email to the Admin of the Facebook page.

#### Email Notification

1. Go to the **Rules** page of the Chatbot you would like to set up

2. Use the following example code to setup the bot behavior with _Email Notification_

    ```xml
    <Notification>
        <bot>
            <msg>Got it, [[firstname]]! We've notified someone to help
    you with your inquiry. Hang on and help is on the way!</msg>
            <notif>1</notif>
            <email>
                <to>jon.bustos@beschatbot.com</to>
                <subject>Hello BES Tutorial - Inquiry</subject>
                <message>Hi BES,
    Your customer [[firstname]] wants to chat.
    Please accommodate the inquiry by logging in to your Facebook Page
    as soon as possible.
    Thanks,
    BES
                </message>
            </email>
            <msg>Is there anything else we can helo you with, [[firstname]]?</msg>
            <quick_replies>
                <title>Yes</title>
                <payload>teachMe</payload>
            </quick_replies>
            <quick_replies>
                <title>No, thanks!</title>
                <payload>endConversation</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </Notification>
    ```

