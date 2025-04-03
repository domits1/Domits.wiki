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

## Class Diagram

![class diagram web chat drawio](https://github.com/user-attachments/assets/953d3dd1-4539-40c2-99fb-bcfcb5cf13de)

## Sequence Diagram

![Sequence diagram Web messaging drawio (1)](https://github.com/user-attachments/assets/e99aadaf-2086-4980-b511-857f6d40ab60)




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

# Redirection System for Starting a Chat from the Listing Details Page

In the chat application, there's a redirection system that allows users to seamlessly navigate from a listing details page to the chat interface with the correct recipient ID. This functionality is implemented in the handleStartChat function, which is called when a user wants to start a chat with the listing's host.
## Key Components and Functionality

1.  Recipient ID: The ID of the user (host) with whom the chat will be initiated.
2.  Navigation: The use of React Router's navigate function to change the URL and direct the user to the chat interface.

**Relevant Code**

```
const handleStartChat = () => {
    const recipientId = hostID;
   
    navigate(`/chat?recipient=${hostID}`);
};
```

## Explanation:

   ** Extract Recipient ID:**
1. The recipientId is set to hostID, which presumably comes from the listing details.
2. hostID represents the user ID of the listing host.

**    Navigate to Chat:**
        1. The navigate function from react-router-dom is used to redirect the user to the chat interface.
        2. The URL is updated to include a query parameter recipient with the value of hostID.

## How It Works

1.     User Action:
        When a user decides to start a chat with the host of a listing, the handleStartChat function is triggered (e.g., by clicking a "Chat with Host" button).

2.     Setting the Recipient ID:
        The function assigns the hostID to the recipientId variable. This hostID is the unique identifier of the listing's host.

3.     Redirecting to the Chat Page:
        The navigate function constructs a new URL: /chat?recipient=${hostID}.
        This URL includes a query parameter that passes the host's user ID to the chat component.

4.     Handling in Chat Component:
        Inside the Chat component, the useEffect hook monitors changes in the URL.
        When the URL changes and includes the recipient parameter, the Chat component extracts this parameter and sets the recipientId state.
        This ensures that the chat interface is correctly set up to show the conversation with the specified recipient.

## Example Scenario

**    Listing Details Page:**
        A user browses a listing and decides to contact the host.

**    Trigger handleStartChat:**
        The user clicks a button to start a chat with the host, triggering the handleStartChat function.

**    URL Update and Navigation:**
        The navigate function updates the URL to /chat?recipient=hostID.
        The user is redirected to the chat page.

**    Chat Component Initialization:**
        The Chat component reads the recipient query parameter from the URL.
        The recipientId state is set to hostID, ensuring that messages are fetched and displayed for the conversation with the host.

**Conclusion**

This redirection system effectively ties the listing details page to the chat functionality. By passing the recipient ID through the URL, it ensures that the chat component can correctly identify and display the conversation with the appropriate user. This seamless navigation enhances the user experience by providing a straightforward way to initiate chats from listings.

# User List Functionality in the Chat Component

The user list functionality in the chat component is designed to display a list of users with whom the current user has had chat interactions. This list helps users to quickly select a conversation partner and view unread messages. Here's an explanation of how this functionality is implemented.

**Key Elements**

1. State Variables:

*  chatUsers: Stores the list of users involved in chat conversations.
*  unreadMessages: Keeps track of the number of unread messages from each user.
*  selectedUser: Stores the currently selected user for the chat.

2. Fetching Chat Users:

* The function fetchChatUsers retrieves all users who have chatted with the current user and sorts them by the timestamp of their last message.

3. Fetching Unread Messages:

* The function fetchUnreadMessages fetches and counts the unread messages for the current user.

4. User Selection and Chat Opening:

* When a user in the list is clicked, the handleUserClick function updates the selected user and marks their messages as read.

**Code Explanation**
```
const [chatUsers, setChatUsers] = useState([]);
const [unreadMessages, setUnreadMessages] = useState({});
const [selectedUser, setSelectedUser] = useState(null);
const userId = user.attributes.sub;

useEffect(() => {
    fetchChatUsers();
    fetchUnreadMessages();
}, []);
```
**State Initialization**: State variables are initialized to store chat users, unread messages, and the selected user.
**Fetching Data on Mount**: The fetchChatUsers and fetchUnreadMessages functions are called when the component mounts to populate the user list and unread message counts.

**Fetching Chat Users**
```
const fetchChatUsers = async () => {
    try {
        const response = await API.graphql({ query: queries.listChats });
        const allChats = response.data.listChats.items;

        const uniqueUsers = [...new Set(allChats.flatMap(chat => [chat.userId, chat.recipientId]))]
            .filter(id => id && id !== userId && id !== '7e50fbfa-3b06-486d-a96c-21a3a93b1647' && id !== '383e96b7-7cd1-4377-83a4-5454ed9c9374');

        const usersWithData = [];

        uniqueUsers.forEach(id => {
            const userChats = allChats.filter(chat =>
                (chat.userId === id && chat.recipientId === userId) ||
                (chat.recipientId === id && chat.userId === userId)
            );

            if (userChats.length > 0) {
                const lastMessageTimestamp = Math.max(...userChats.map(chat => new Date(chat.createdAt).getTime()));
                usersWithData.push({
                    userId: id,
                    lastMessageTimestamp
                });
            }
        });

        const filteredUsersData = usersWithData.sort((a, b) => b.lastMessageTimestamp - a.lastMessageTimestamp);

        setChatUsers(filteredUsersData);
    } catch (error) {
        console.error("Error fetching chat users:", error);
    }
};
```

**GraphQL Query:** The function sends a GraphQL query to fetch all chat messages.
**Unique Users:** It extracts unique user IDs from the chat messages, excluding the current user and some hardcoded IDs.
**User Data Aggregation:** For each unique user, it finds the timestamp of their last message and stores it.
**Sorting and Setting State:** Users are sorted by their last message timestamp in descending order, and the state is updated with this list.

**Fetching Unread Messages**

```
const fetchUnreadMessages = async () => {
    try {
        const unreadMessagesResponse = await API.graphql({
            query: queries.listChats,
            variables: {
                filter: {
                    recipientId: { eq: userId },
                    isRead: { eq: false }
                }
            }
        });

        const unreadMessagesById = unreadMessagesResponse.data.listChats.items.reduce((acc, chat) => {
            const { userId } = chat;
            acc[userId] = (acc[userId] || 0) + 1;
            return acc;
        }, {});

        setUnreadMessages(unreadMessagesById);
    } catch (error) {
        console.error("Error fetching unread messages:", error);
    }
};
```

**GraphQL Query:** This function sends a query to fetch unread messages where the current user is the recipient.
**Counting Unread Messages:** It reduces the list of unread messages into a dictionary, counting unread messages for each user.
**Updating State:** The state is updated with the count of unread messages per user.

**User Click Handling**

```
const handleUserClick = async (userId) => {
    setSelectedUser({ userId });
    const channelName = generateChannelName(userId, userId);
    setChannelUUID(channelName);
    updateRecipientIdInUrl(userId);
    setIsChatOpen(true);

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

**Selecting a User:** When a user is clicked, their ID is set as the selectedUser, and the chat view is opened.
**Marking Messages as Read:** Unread messages from the selected user are marked as read, updating their status in the backend.
**Fetching Chats:** The chat messages for the selected user are fetched and displayed.

## Conclusion
The user list functionality in the chat component provides a user-friendly interface for navigating chat conversations. By fetching and displaying users based on their chat activity and unread messages, it ensures that users can easily manage their chat interactions. The implementation handles data fetching, state updates, and user interactions efficiently to create a seamless chat experience.
