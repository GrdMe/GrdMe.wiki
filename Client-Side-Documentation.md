# Client Side Documentation
The client side code is broken down into five components: the background page, the browser action, the content script, the secure text popup, and local storage

## Background Page
The background page is pulled from src/background/index.js and compiles to dist/background.js. This script handles the creation of websockets, and contains most of the library style functions for shared functionality between other portions of the extension. This includes the axolotl crypto and the api requests to the key server.

## Browser Action
The browser action code controls the GrdMe popup that is accessed from the extension toolbar. Webpack pulls from src/browser_action/index.js and compiles it into dist/browser_action.js. The HTML file src/browser_action/index.html pulls in the script /dist/browser_action.js for both JavaScript and CSS. src/browser_action/popup.js contains the JavaScript code imported into the index.js. It has code that onload adds the HTML elements that allows the popup to have tabs.

## Content Script
The content script controls the code that parses the webpage when the document finishes loading. It searches for the GrdMe tags and uses local storage to appropriately replaces each of them with one of the following:
+ Deciphered message
+ Unable to read message
+ Button for adding contact
+ Message identifying your own key tags
+ Message for invalid format

It is located in src/content_script/index.js

## Secure Text Popup
The secure text popup is the popup triggered by Ctrl + E (or Cmd + E on Mac) used for encrypting messages. The code is located in src/browser_action/secureTextPopup.(js|css|html). When the user clicks the button to encrypt + send the message, the function called will create the message tag and copy it to the users keyboard. It will also store the message in local storage and for each user in the selected group, send the message to each user encrypted with their key.

## Local Storage
The extension will use local storage to hold state information as well as contacts, groups, and messages. Utilizing chrome.storage.local, we use the following schema in the StorageManager prototype (currently located in src/browser_action/popup.js and src/content_script/index.js):

contacts

    contactName: {
        serverName: string
        devices: [
            {
                deviceID: base64 encoded string
                session: Session object
            },
        ]
    }


groups

    groupName: {
        members: {
            memberName1: true, (memberName := local contact key)
            memberName2: true,
        }
    }


messages

    messageID: {
        ciphertext: string
        plaintext: string
        contact: string (key in contacts)
        group: string (key in groups)
        timestamp: int
    }
