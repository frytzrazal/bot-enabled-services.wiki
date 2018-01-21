## Using User Profile information `[[firstname]]`

You may personalize the messages sent by your bot to users by including their **User Profile Information**.

### Setting up a _User Profile Information_

1. Login to your BES Platform account, and click the **Settings** button of the Chatbot you like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/42.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/43.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/44.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/45.png]]

## Automatically turn on/off your chatbot `<boton><botoff>`

In situations where you what to hand over the controls to Admin users, you can set up rules to trigger the **bot sleep mode**. You can wake up the bot by clicking the bot icon on the Chat Sessions page of the BES platform.

### Enable/Disable your Chatbot

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/46.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/47.png]]

## Send notifications from your chatbot `<notif>`

You can also set rules as to when a session should notify Admin users.

### Chat Session Notification

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/48.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/49.png]]

## Send e-mail from your chatbot `<email>`

You can also set up rules to allow your bot to hand-off communication with the user to Admin, i.e. User requests to talk to someone directly instead of talking to a chatbot. In these situations, a user notification is triggered on the dashboard page of the platform as well as sending a separate email to the Admin of the Facebook page.

### Email Notification

1. Go to the **Rules** page of the Chatbot you would like to set up

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/50.png]]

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

    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/51.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/52.png]]
    [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/53.png]]