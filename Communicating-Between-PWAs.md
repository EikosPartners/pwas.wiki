# Communicating Between PWAs

## Socket.io

[Socket.io](https://socket.io/) enables real-time, bidirectional and event-based communication.

Messages are sent to through Socket.io from one PWA to another to communicate event-based changes like filtering data and theming adjustments. 

## Messages 

To maintain functional communication between PWAs we have established a standard message structure:

```
{
    source: "BubbleChart",
    dataSource: "/",
    data: <data you wish to filter by>

}
```
By building messages using this standardized structure, processing the messages is made simple. This means that the message must convey an intended behavior by passing a specific piece of data and using the appropriate message type.

### Message Types

Message types inform the receiver how to handle a given message. 

#### Filter

- **filterByDate**

    Requires a *date* string passed into message.data key

- **filterByProject**

    Requires a *project* string passed into message.data key

- **filterBySeverity**

    Requires a *severity* number passed into message.data key

- **filterByRaisedBy**

    Requires a *raisedBy* string passed into message.data key

- **filterByDateAndSeverity**

    Requires an object passed into message.data key that stores date and severity values


