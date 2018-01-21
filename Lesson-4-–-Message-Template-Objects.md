There are multiple structured message template types that your bot can use to interact with your users.

## Button Template

The **Button Template** allows your bot to send text messages together with buttons that can be used to request response from your users.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/button-template) for more details.

### Setting up a _Button Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/33.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/34.png]]

### Fields

| Field Name | Description | Required |
|--|--|--|
| `template_type` | Refers to the template type use, set to `button` | Y |
| `text` | Text message that appears on top of the buttons. Must be up to **640 characters** and must be **UTF-8 encoded** | Y |
| `buttons` | Up to 3 buttons that are in `call_to_actions` format | Y |


## Generic Template

The **Generic Template** allows your bot to send items to your users in a horizontal scrollable carousel format. Each item has the following components: 
- image attachment
- text
- button

These items can be tapped by users to provide input to your bot.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/generic-template) for more details.

### Setting up a _Generic Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/35.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/36.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/37.png]]

### Fields

| Field Name | Description | Required |
|--|--|--|
| `template_type` | Refers to the template type use, set to `generic` | Y | 
| `image_url` | URL of the image file | Y |
| `elements` | The data for each bubble in the message. Up to **10 elements** only | Y |

## List Template

The **List Template** allows your bot to present a set of items in a vertical manner.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/list-template) for more details.

### Setting up a _List Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/38.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/39.png]]

### Fields

| Field Name | Description | Required |
|--|--|--|
| `template_type` | Refers to the template type use, set to `list` | Y | 
| `image_url` | URL of the image file | Y |
| `elements` | The data for each bubble in the message. Up to **4 elements** only | Y |


## Quick Replies

**Quick Replies** allows your bot to present buttons as a way for users to respond to a message. Quick replies can include a text or an image.

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/send-api-reference/list-template) for more details.

### Setting up a _List Template_

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/40.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/41.png]]

### Fields

| Field Name | Description | Required |
|--|--|--|
| `payload` | The text that will be sent to your Main Program to trigger the conversation with your user<br><br> `payload` is limited to **1000 characters** | Y |