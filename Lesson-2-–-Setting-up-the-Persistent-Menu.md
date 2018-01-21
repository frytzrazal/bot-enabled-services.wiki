## The _Persistent Menu_ Object

The **Persistent Menu** allows end-users direct access to you bot’s top-level features and flow, this menu is constantly available at the lower part of the Messenger screen. A Persistent Menu can only be used when a **Get Started Button** is set up. 

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/messenger-profile/persistent-menu) for more details.

### Setting a _Persistent Menu_

1. Login to your BES Platform account, and click the **Settings button** of the Chatbot you like to set up:

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/14.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/15.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/16.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/17.png]]

### Fields

| Field Name | Description | Required |
|--|--|--|
| `locale` | Only menus whose locale matches the user’s locale will Y be displayed. At least one menu item should have a locale value set to default as fall back if none matches the user’s locale.<br><br> See the list of supported locales. | Y |
| `composer_input_disabled` | This determines if users are allowed to interact with your bot via menus, buttons, postbacks, and webviews. | N<br>Defaulted to `false` if not specified. |
| `call_to_actions` | The top-level menu items users are allowed to tap. | If `composer_input_disabled` field is set to `false`, this field must be populated. |

## _Persistent Menu Object_ with _Sub-menu_

The Persistent Menu is limited to having only up to 3 top-level items. You may create sub-menus by setting the `call_to_actions` type to `nested`. Sub-menus are allowed to have up to 5 items. You are allowed up to 3 hierarchical levels of menus.

### Setting a _Persistent Menu_ with _Sub-menu_

1. Login to your BES Platform account, and click the **Settings** button of the Chatbot you like to set up:

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/18.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/19.png]]

4. Use the following Example code to setup the **Persistent Menu > Others > Powered by BES** bot behavior

    ```xml
    <aboutBES>
        <bot>
            <msg>We want to provide SMEs in the Philippines the ability to integrate
    chatbots in their businesses.
    We believe in the benefits of chatbots and their capability to automate
    business processes and strengthen customer connections for every Filipinos!</msg>
            <quick_replies>
                <title>Get Started</title>
                <payload>Get Started</payload>
            </quick_replies>
            <goto>start</goto>
        </bot>
    </aboutBES>
    ```

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/20.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/21.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/22.png]]

### Fields

| Field Name | Description | Required |
|--|--|--|
| `type` | Valid values are `web_url`, `postback`, or `nested` | Y |
| `title` | Button title displayed on the menu. | Y |
| `url` | Refers to the url opened in a mobile browser if a `web_url` button is tapped | Y, if type is `web_url` |
| `payload` | Refers to the data sent back to the bot via webhook if a `postback` button is tapped. | Y, if type is `postback` |
| `call_to_actions` | The list of nested menu items that are available for the user in the expanded menu level | Y, if type is `nested` |