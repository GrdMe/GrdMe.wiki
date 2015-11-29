## Registration
Registration is handled when first using the extension. If the user is new to Grd.Me, the extension will generate both a long term key and device ID and share them with the server. If the user is adding Grd.Me to a new device, they will manually add the long term key and the extension will generate a device ID that it will share with the server. Devices will also generate and share prekeys with the server. (There are no usernames/passwords, the unique long term keys take place of this).

## Key Tags
Users will post their GrdMe key tags on websites to exchange them with other users in order to exchange messages. The tags will be in the form: ((GrdMe!<base64(<4bits:version><4bits:type><256bits:id><256bits/32chars:petname>)>)). The extension will detect the tag and prompt the user to add the key to their contacts or not. If yes, the extension will contact the server to get device IDs associated with the key.

## Group Management
Users will send messages only to groups, not directly to other users (although a group can contain a single user). The extension popup will contain a tab for group management where the user can create groups by adding any contacts they have stored from key tags.

## Messages
Messages to a group, once encrypted, will be in the form "((GrdMe!"+base64(version)+base64(type)+base64(time_nonce)+base64(inner_key)+"))"

## Sending Messages
When a user wants to send a message, they will press Ctrl + E within the browser to open the Text Secure Popup to write their message. This popup will be isolated from the webpage so that the page cannot access the message before it is encrypted. After composing the message, the user will select which group to send it to, and press Ctrl + E to close the popup and copy the encrypted message to their clipboard. In the background, for each contact's device for each contact in the group, the extension will encrypt the message with the device prekey. The extension will then send all of these encrypted messages to the server, so that the server can send these messages to the correct devices so that the devices can decipher the group message.

## Receiving Messages
When a user is sent a message, the server will send them the group key, encrypted by their device key, to get the key to decipher the group message. This will then be stored in the local message database. When the user then encounters a message tag on a webpage, the extension will then check the local database to see if it can decipher it. If it can, the message will appear in plaintext on the webpage with a GrdMe icon, otherwise it will say unable to decipher message.

## Extension Popup
The extension popup is used for group management and settings. You can use it to create groups and add and delete members.

## Local Storage
The extension will use local storage to hold state information as well as contacts, groups, and messages. Utilizing chrome.storage.local, we use the following schema:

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


## Background Scripts
The background scripts will be used in two ways: reading the DOM of the webpages for GrdMe tags and deciphering their messages; and receiving messages from the server.