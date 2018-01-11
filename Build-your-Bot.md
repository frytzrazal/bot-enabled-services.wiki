## Lesson 1 – Setting up the _Greeting_ Text and the _Get Started_ Button

### The Greeting Text Object
The Greeting text is used for communicating your bot’s functionality to your end-user, and is only shown the first time the user interacts with the Page on Messenger. If the greeting text is not set, the standard greeting set or the page description will be shown. The greeting text can also be personalized with the User’s name. See the [official FB documentation](https://developers.facebook.com/docs/messenger-platform/messenger-profile/greeting-text) for more details.

#### Setting the Greeting Text
1. Login to your BES Platform account, and click the “Settings” button of the Chatbot you like to setup:

2. Use the following sample code to setup the standard greeting text:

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

3. The greeting text can be personalized using the person's name by using the following strings:  
`[[firstname]]`, `[[lastname]]`, `[[fullname]]`

    Example code using a personalized greeting text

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

    | Field Name | Description | Required |
    |--|--|--|
    | `locale` | The greeting text can be customized depending on the user locale. See complete list of supported locales. | Y |
    | `text` | The greeting text for the specific locale <br><br> `text` must be UTF-8 and has a 160 character limit. | Y |

