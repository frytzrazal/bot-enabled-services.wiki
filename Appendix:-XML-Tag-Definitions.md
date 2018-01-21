| XML Tag | Description | Type | Use Cases | Mandatory |
|--|--|--|--|--|
| `<rules>` | Mandatory tag to create a Bot | Object | Initialize Bot Program | Yes |
| `<start>` | Mandatory tag to define initial Bot & Human interaction | Object | Create first script for Bot & Human Interaction<br><br> Typically contains the work flow after user clicks **Get Started** | Yes |
| `<bot>` | Used when generating Bot replies | Object | Commonly used together with `<msg>`, `<payload>` tags | No |
| `<human>` | Used when waiting for End-User input | Object | | No | 
| `<msg>` | Contains text messages originating from the Bot | Attribute | Used for sending text replies to the User | No |
| `<list>` | Contains the List of Options originating from the Bot | Attribute | Used for sending a List of Options to the User | No |
| `<goto>` | | Attribute | | No |
| `<title>` | | Attribute | | No |
| `<payload>` | | Attribute | | No |
| `<quick_replies>` | Quick Replies provide a way to present buttons to the user in response to a message. | Object | Quick Replies appear prominently above the composer, with the keyboard less prominent.<br><br> When a quick reply is tapped, the message is sent in the conversation with developer-defined metadata in the callback.<br><br> After the user taps one, they are dismissed, which prevents the scenario where users could tap on buttons attached to old messages in a conversation.<br><br> Quick Replies contain text and an optional image.<br><br> [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/54.png]]<br><br> You can also use Quick Replies to prompt a person for their location.<br><br> [[https://github.com/frytzrazal/bot-enabled-services/blob/master/images/screenshots/55.png]]| No |
| `<title>` | | Attribute | | No |
| `<subtitle>` | | Attribute | | No |
| `<type>` | | Attribute | | No |
| `<template_type>` | Can be generic or list | Attribute | The List Template is a template that allows you to present a set of items vertically. It can be rendered in two different ways.<br><br> Each item may render a button which can be used as a call-to-action. You can also provide a URL to be opened when an item is tapped.<br><br> Each list template message can also have up to one (1) global button which will be rendered below the item list. | No |
| `<elements>` | | Object | | No |
| `<image_url>` | | Attribute | | No |
| `<buttons>` | | Object | | No |
