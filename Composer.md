The card designer defines a web component that will be used when someone is posting to Channels using this type of card.  The Channels client creates a web container and injects an instance of the composer component.

The role of the composer is to provide a user interface that the person who is posting will use to determine the experience of each Channel user who sees the resulting card.  The composer is also able to provide default information to Channels about how to pre-populate other fields that a user will see when they are posting a card using this card type, such as the title, text, image, etc.

Here is a trivial example of a composer component:

```html
<link rel="import" href="../polymer-channels-card/polymer-channels-card.html">
<link rel="import" href="../paper-button/paper-button.html">
<dom-module id="card-sample">
  <template>
    <div>
      <paper-button on-click="onSendClick" raised>Send</paper-button>
    </div>
  </template>
  <script>
    class CardSampleComposer extends PolymerChannelsCardComposer {
      static get is() { return 'card-sample-composer'; }
      onSendClick() {
        this.send({ text: "hello world"});
      }
    }
    window.customElements.define(CardSampleComposer.is, CardSampleComposer);
  </script>
</dom-module>
```

The main job of the composer component is to establish the initial state that will be presented to viewer components when they are instantiated when a user opens a card of this type.  That state information can contain anything that can be serialized using JSON.  

There are two `<link>` tags at the top to import dependencies.  Then there is a `<dom-module>` tag that defines the component.  This uses the new [web components](https://www.webcomponents.org/introduction) standard to define a new browser tag.  

The `CardSampleComposer` class is the code behind the composer component.  You'll see that it extends `PolymerChannelsCardComposer` which is base class that makes it easy for the composer to interact with the Channels client.  In this trivial example, when the user composing a card clicks on the button, the `onSendClick` method is called which calls `this.send` on the base class, passing in the state information to be given to each viewer component when it is instantiated.  In this example, it contains one string property called `text` with some canned data.

## Initial State

In a more realistic example, the data passed to the `this.send()` method will be populated based on information that is provided by the user composing the card.  For example, the `<template>` might contain a textbox whose value is used as part of the initial state information.  Whatever is included in the call to `this.send` will be used to initialize the sharedState property for this card.  When each viewer is instantiated, it is initialized with the sharedState for the card at that time.  (It is possible for viewers to update this state as well.)

## Files

In some cases, the composer may want to include files as part of the initial state.  For the example, the user composing the card might provide a photo or video.  These files cannot be stored directly in the initial state information.  Instead, the composer component can use another API on the base class to upload a file.  This will return a URL that can be included in the state information.  For example, suppose there is an `<input type="text">` tag in the `<template>`.

```javascript
const f = document.getElementById('input').files[0];
this.upload(f).then((url) => {
   this.send({text: "hello", imageUrl: url});
});
```

The `<input>` element provides an array of files that the user has selected.  The first of these is passed to `this.upload()` which returns a Promise when that file has been uploaded and provides the URL where that file can be fetched by anyone with that URL.  This URL is included in the state information that is passed to `this.send()`.

## Card Common State

When a card appears in a Channel user's feed, it presents certain information such as a title, text, image, etc.  If the composer does not provide this information, then the user who is posting the card will be asked for it before finishing the post operation.  The composer can provide some or all of this information by calling `this.setCardInfo`, passing in an object containing some or all of that information.  For example:

```javascript
this.setCardInfo({
   title:  "Vacation Photos",
   text: "You're gonna love these!",
   imageUrl: "https://...",
   skipConfirm: true
});
```

The `skipConfirm` flag, if true, tells Channels that the information about the card has already been provided by the composer and Channels doesn't need to ask the user for this information.

