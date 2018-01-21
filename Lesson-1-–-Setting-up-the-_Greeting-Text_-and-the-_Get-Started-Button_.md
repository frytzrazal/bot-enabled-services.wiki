<br>

#### Lessons under _Build Your Bot_:

* Lesson 1 – Setting up the _Greeting Text_ and the _Get Started Button_
* [Lesson 2 – Setting up the _Persistent Menu_](#lesson2)
* [Lesson 3 – _Message Content_ Objects](#lesson3)
* [Lesson 4 – _Message Template_ Objects](#lesson4)
* [Lesson 5 – Other Features of BES Platform](#lesson5)

<br>

## The _Greeting Text_ Object
The **Greeting Text** is used for communicating your bot’s functionality to your end-user, and is only shown the first time the user interacts with the Page on Messenger. If the greeting text is not set, the standard greeting set or the page description will be shown. The greeting text can also be personalized with the User’s name. 

See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/messenger-profile/greeting-text) for more details.

### Setting the Greeting Text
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

### Fields

| Field Name | Description | Required |
|--|--|--|
| `locale` | The _Greeting Text_ can be customized depending on the user locale. See complete list of supported locales. | Y |
| `text` | The _Greeting Text_ for the specific locale <br><br> `text` must be UTF-8 and has a 160 character limit. | Y |

## The _Get Started Button_ Object
The welcome screen normally includes a personalized message providing information of your bots capabilities, as well as the Get Started button. The **Get Started** button resolves the issue of users not knowing how to start a conversation with your bot. 

### Setting a _Get Started Button_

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

### Reminders

- The welcome screen is only shown **the first time** the user interacts with the Page on Messenger. 
- Only admins, developers, and testers of the app can see it when the app is in **development mode**.
- You must set a Get Started button if you also wish to use [persistent menu](https://developers.facebook.com/docs/messenger-platform/reference/messenger-profile-api/persistent-menu).

### Fields

| Field Name | Description | Required |
|--|--|--|
| `payload` | The text that will be sent to your Main Program to trigger the conversation with your user<br><br> `payload` is limited to 1000 characters | Y |