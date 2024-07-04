Web chat
* [Milestone Web: Messaging](https://github.com/domits1/Domits/milestone/16)
* [Presentation Messaging](https://docs.google.com/presentation/d/1sK-o0pB0bkBA0qR2RcO6sPkPUsW7pdcKT-_FwWyqgX0/)
* Messaging system ([AWS messaging](https://aws.amazon.com/messaging/), [SQS](https://aws.amazon.com/sqs/), [SNS](https://aws.amazon.com/sns/), [SES](https://aws.amazon.com/ses/))

The Chat component is a React functional component that serves as a chat interface. It includes features such as real-time message updates, user-specific chat histories, unread message notifications, and image uploads. The component uses AWS Amplify for backend operations, including GraphQL queries and subscriptions for data fetching and real-time updates.

## Key Imports

  *   React and Hooks: The core of the component, using useState, useEffect, and useRef.
  *   AWS Amplify: Provides the API, graphqlOperation, and Auth modules for interacting with backend services.
  *   AWS Amplify UI: For authentication.
  *   GraphQL Operations: Queries, mutations, and subscriptions for interacting with the GraphQL API.
  *   React Router: For navigation and handling URL parameters.

## State Variables

  *   chats: Stores the list of chat messages.
  *   newMessage: Holds the value of the new message input.
  *   showDate: Tracks whether to show the date of the last message.
  *   unreadMessages: Stores unread message counts for each user.
  *   lastMessageDate: Keeps track of the last message date.
  *   selectedImage and imageUrl: For handling image uploads.
  *   recipientId: The ID of the current chat recipient.
  *   selectedUser: Stores data about the selected user.
  *   chatUsers: List of users in the chat.
  *   channelUUID: Unique identifier for the chat channel.

## useRef

  *     chatContainerRef: A reference to the chat container, used to scroll to the bottom of the chat when new messages are added.

## Functions

  *   getUUIDForUser: Generates or retrieves a UUID for a user.
  *   generateChannelName: Generates a channel name based on user IDs.
  *   handleImageUpload: Handles image file selection and sets the imageUrl.
  *   fetchChats: Fetches chat messages between the current user and the recipient.
  *   fetchChatUsers: Fetches and processes the list of users that the current user has chatted with.
  *   fetchUnreadMessages: Fetches unread messages for the current user.
  *   handleUserClick: Handles selecting a user to chat with and marks messages as read.
  *   sendMessage: Sends a new chat message.
  *   updateRecipientIdInUrl: Updates the URL to reflect the current chat recipient.
  *   isToday: Checks if a given date is today.

## useEffect Hooks

   *  Subscription Setup: Sets up a subscription to listen for new chat messages.
   *  Recipient ID Change: Fetches chats whenever the recipientId changes.
   *  URL Change: Updates the recipient ID from the URL query parameter.
   *  Chats Update: Scrolls the chat container to the bottom when new chats are added.
   *  Initial Data Fetch: Fetches initial chat users and unread messages.

## Main JSX Structure

   *  Main Container: The top-level container for the chat component.
*     Chat Heading: A heading for the chat section.
*     Chat Container: Contains the main chat interface and user list.
*         Pages Component: Placeholder for additional page components.
*         Chat Section:
*             Message Area: Displays the chat messages and input field.
*                 Image Display: Displays the selected image if any.
*                 Input Field and Send Button: For typing and sending messages.
*             User List: Displays a list of users with unread message notifications.

## Detailed Functionality

  *   Real-time Updates: The component subscribes to new chat messages using AWS Amplify subscriptions.
*     Fetching Data: On component mount and when specific states change (e.g., recipientId), it fetches chat data, chat users, and unread messages.
*     Image Upload: Users can upload and display images in the chat.
*     Message Sending: Sends messages to the backend and updates the chat list.
*     Unread Messages: Tracks unread messages and updates their status when the user selects a chat.

This component provides a comprehensive chat interface with real-time capabilities, user management, and seamless data integration using AWS Amplify. As a new developer, understanding the state management, data fetching, and real-time updates will be crucial for maintaining and extending this component.


# GraphQL Mutations in the Chat Component

The Chat component uses GraphQL mutations to interact with the backend API, specifically to create and update chat messages. Here's a breakdown of how these mutations are used within the component:
Importing Mutations

The mutations are imported from the ../../graphql/mutations file, which contains the GraphQL definitions for creating and updating chat messages.


```
import * as mutations from "../../graphql/mutations";
```

## Sending a New Message

The sendMessage function is responsible for sending new messages. It uses the createChat mutation to add a new message to the backend.



```
const sendMessage = async () => {
    if (!newMessage.trim() || !selectedUser || !selectedUser.userId) return;

    const recipientIdToSend = selectedUser.userId;

    try {
        const result = await API.graphql({
            query: mutations.createChat,
            variables: {
                input: {
                    text: newMessage.trim(),
                    userId: userId,
                    recipientId: recipientIdToSend,
                    isRead: false,
                    createdAt: new Date().toISOString(),
                    channelID: channelUUID
                },
            },
        });

        console.log("Message sent successfully:", result);
        setNewMessage('');
        setShowDate(true);
        setLastMessageDate(new Date());
        await fetchChats(recipientIdToSend);
        await fetchChatUsers();
    } catch (error) {
        console.error("Error sending message:", error);
    }
};
```

## Key Points:

*     Check Message and User: Ensures the message is not empty and a recipient is selected.
*     GraphQL Call: Uses API.graphql to call the createChat mutation with the necessary variables.
*     Update State: Clears the message input and updates the chat list and users.

## Marking Messages as Read

The handleUserClick function marks messages as read when a user is selected. It uses the updateChat mutation to update the isRead status of messages.

```
const handleUserClick = async (userId) => {
    setSelectedUser({ userId });
    const channelName = generateChannelName(userId, userId);
    setChannelUUID(channelName);
    updateRecipientIdInUrl(userId);

    try {
        const unreadMessagesIds = chats
            .filter(chat => chat.recipientId === userId && chat.isRead === false)
            .map(chat => chat.id);

        await Promise.all(unreadMessagesIds.map(async id => {
            try {
                await API.graphql({
                    query: mutations.updateChat,
                    variables: {
                        input: {
                            id: id,
                            isRead: true
                        }
                    }
                });
            } catch (error) {
                console.error("Error updating read status:", error);
            }
        }));

        setUnreadMessages(prevState => ({
            ...prevState,
            [userId]: 0
        }));
    } catch (error) {
        console.error("Error updating read status:", error);
    } finally {
        fetchChats(userId);
    }
};
```

## Key Points:

  *   Select User: Updates the selected user and channel UUID.
  *   Find Unread Messages: Filters chats to find unread messages for the selected user.
  *   GraphQL Call: Uses API.graphql to call the updateChat mutation for each unread message.
  *   Update State: Marks messages as read and updates the unread messages state.