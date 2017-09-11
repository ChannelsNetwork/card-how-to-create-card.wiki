The second part in defining a new type of card is to create a web component for the viewer.  This will be used by the Channels client when anyone opens a card of this type.

Here is an example of a trivial viewer component definition:

```html
<link rel="import" href="../polymer-channels-card/polymer-channels-card.html">
<dom-module id="card-sample-viewer">
  <template>
    <div>{{sharedState.text}}</div>
  </template>
  <script>
    class CardSampleViewer extends PolymerChannelsCardViewer {
      static get is() {
        return 'card-sample-viewer';
      }
    }
    window.customElements.define(CardSampleViewer.is, CardSampleViewer);
  </script>
</dom-module>
```

When a Channels user opens a card, the client will create a web container, inject a tag based on the viewer component, and instantiate that element using the appropriate state information.  

You'll see that `CardSampleViewer` extends `PolymerChannelsCardViewer`, a base class that handles a lot of the "plumbing" for the viewer.  

First, to explain what this sample viewer does, note that the `<template>` tag contains a `<div>` tag that contains `sharedState.text` wrapped in double braces.  The double braces are part of Polymer's data binding mechanism.  So this says, "Display inside this div the value of the 'text' member of the 'sharedState' property of this object."  The `sharedState` property is initialized by the base class using the state information for this card based on information provided when the card was posted by the composer.  For example, if the composer called `this.send({text: "hello world"})`, then the viewer will display "hello world" inside that `<div>`.

Similarly, if the composer had provided the URL of an uploaded image in an "imageUrl" member, then the viewer could include an `<img src="{{sharedState.imageUrl}}">` tag to display that image.

In this way, the composer can customize the viewing experience of the card by providing various types of state information that the viewer component can use when displaying the card.

Note that Polymer supports other kinds of data binding to allow for more sophisticated structures such as displaying tables of information using a `<template is="dom-repeat">` tag.  For more information, see [Polymer Data System](https://www.polymer-project.org/2.0/docs/devguide/data-system).

## Shared State

The property is called "sharedState" because all viewers of the card share that same information.  It is originally initialized based on the information provided by the composer (using `this.send(sharedState)`).  

It is also possible for viewers to update this state.  For example, you may want a card that has state that is shared by all viewers of that card.  An example of this is when a card is used for taking a poll of viewers.  

To set some piece of shared state, the viewer calls `this.setSharedState("fruit", "banana")` and refers to it using `this.sharedState.fruit` or binds to it using `{{sharedState.fruit}}`.  Data binding is very convenient here because when some other user updates shared state, the base class will take care of updating the corresponding bound data -- resulting the user interface being updated automatically without any additional code.  In our poll example, as others are voting, you will see those vote tallys changing in real time.

## User State

For some cards, you may want to keep around state information so that when a user opens the same card a second time, that state information can be used to "remember" something about the last time the card was opened by that user.  For example, suppose the card displays a photo array and you want to return the user to the same photo they were last viewing when they open the card again.  This is separate from shared state because each user has their own copy of this state.  (However if the same user accesses the card from different clients, they will be sharing this user state among these clients.)

This is handled using the "userState" property of the viewer.  The viewer code can call `this.setUserState("foo", "bar")` to set this state and can refer to `this.userState.foo` to get that state again later.  Since the userState is a property, you can also use it directly in data binding within the template, such as `<div>{{userState.foo}}</div>`.

## Properties

For both userState and sharedState, the examples shown so far are for simple "properties" -- i.e., name/value pairs.  You can use as many properties as you like.  And each property can contain any value that can be serialized using JSON:  string, boolean, number, and objects.  

Especially for sharedState, there can be race conditions where two different viewers update the same property at the same time.  Channels ensures that these changes are synchronized so that the most recent change will be used by all clients.  Viewer implementations do not need to worry about a shared property on two cards getting "out of sync".

For numeric properties, in some cases you may prefer to use `this.incrementSharedState` instead of `this.setSharedState` when the property is a number that is be incremented (or decremented) by a value.  In this way, race conditions are avoided.  For example, `this.incrementSharedState("counter", 2)` is preferable to `this.setSharedState("counter", this.sharedState.counter + 2)`.

Likewise, if you have a set of properties that are linked so that if one is updated others must be updated to match, then you should bundle these properties into a single object property and use `setSharedProperty` for that object.  This ensures that these changes are "atomic".

## Arrays

In some cases, you may want to use state that consists of tables.  For example, a card that allows viewers to place pins on a map will have a table containing a record for each pin.  To handle this case, you can use `this.addUserStateRecord` or `this.addSharedStateRecord` depending on whether you want the tables specific to the user or shared by all users.  You use `this.updateUserStateRecord` or `this.updateSharedStateRecord` to modify an existing record.  And you use `this.deleteUserStateRecord` or `this.deleteSharedStateRecord` to delete an existing record.  You can reorder a record within its table using `this.moveUserStateRecord` or `this.moveSharedStateRecord`.

Each table has a name and appears within the corresponding data-bound state property.  For example, if you call `this.addUserStateRecord('pins', {name: "office", lat: 37.441883, -122.143019})` then `this.userState.pins` is an array containing one object.  If the object added to a record does not have an "id" property, one will automatically be added with a unique value.  

In some cases, you may want to update a specific member of a record without having to replace the entire record.  This may be important, for example, to avoid certain race conditions.  You can use `this.setSharedStateRecordField` or `this.incrementSharedStateRecordField` for this purpose.  (Likewise, you can also do `this.setUserStateRecordField` and `this.incrementSharedStateRecordField`.) You can use `increment` when the field is a number.

Note that arrays are like special properties, and therefore table names must not conflict with property names within the same set of state (user or shared).

# State-Related API

To summarize:

```javascript
this.addUserStateRecord(tableName, record)
this.updateUserStateRecord(tableName, recordId, newRecord)
this.moveUserStateRecord(tableName, recordId, beforeId)
this.deleteUserStateRecord(tableName, recordId)
this.setSharedStateRecordField(tableName, recordId, fieldName, value)
this.incrementSharedStateRecordField(tableName, recordId, fieldName, incrementBy)

this.addSharedStateRecord(tableName, record)
this.updateSharedStateRecord(tableName, recordId, newRecord)
this.moveSharedStateRecord(tableName, recordId, beforeId)
this.deleteSharedStateRecord(tableName, recordId)
this.setSharedStateRecordField(tableName, recordId, fieldName, value)
this.incrementSharedStateRecordField(tableName, recordId, fieldName, incrementBy)
```

If you are using data binding for arrays, then you don't need to take any special action to deal with changes to your arrays.  However, if you need to handle side-effects (such as updating other fields or displays) when a table is modified, then you can add handlers to your object:

```javascript
onSharedStateTableUpdated(tableName, recordId) {
  ...
}

onUserStateTableUpdated(tableName, recordId) {
  ...
}

```

## Identity

The viewer is able to find out information about the current user.  This can be valuable, for example, on a multi-user game card where you want to identify each player.

## Media

TBD

## Location

TBD

