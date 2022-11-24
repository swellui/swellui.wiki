# Installation

## Get started by installing

`npm install @swellui/react`

## Initialize Swell
Create a config object that you will pass into your SwellUI CommerceProvider.

## Add the SwellUI CommerceProvider
Wrap your app with the CommerceProvider that is provided by SwellUI and pass in your config object.

If you are using a Next.js app it will look something like this.

```js
import { CommerceProvider } from "swellui/react";

 <CommerceProvider config={config}>
    <Components>
 </CommerceProvider>
```

Anything nested inside of the CommerceProvider will have access to the SwellUI hooks and swell-js.

You're ready to go!