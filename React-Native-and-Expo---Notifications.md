# React-Native and Expo
React-Native is a JavaScript framework that helps building native Android and iOS apps. It is based on React, a JavaScript library. React is based on Components, objects that can have other components inside them.
Expo is another framework, which makes React Native APIs easier to use.
## Configuration and creation of a project
First, we need to install Expo and create a project (we need to have previously installed Node.js and git). From a terminal write the following:

`npm install -g expo-cli`

`expo init <ProjectName>`

`cd <ProjectName>`

`npm start`

After that, a windows pops up, where we can see how our project looks while coding it. It has several options to view: in web, in Android and iOS simulator. 
Download **Expo Go** in your phone, and scan the QR code that has appeared in the terminal. This way we can also see how the app is looking so far in our mobile device. 
To make changes, we now need to edit the App.js file, which will be located in C:\Windows\System32\<ProjectName> in Windows systems. When saving the changes, these are immediately displayed in the Expo Go app and the web simulator.

All of the above is explained in the Expo documentation, link below.

## Notifications
There are several ways of creating notifications, but **expo-notifications** could be very useful as it is easy to use and understand. 
Link to the documentation [here](https://docs.expo.io/versions/latest/sdk/notifications/).

## Useful documentation and tutorials
I recommend reading the documentation on React-Native's oficial page. They have a great step by step tutorial that helps understanding the Component concept very clearly. Link [here](https://reactnative.dev/docs/getting-started). We will probably need to take a look [here](https://reactnative.dev/docs/network) when dealing with REST API.

For Expo, the documentation is also very clear and I recommend following their tutorial. Link [here](https://docs.expo.io/get-started/create-a-new-app/).

There is a GitHub repository dedicated to solving errors in React Native as issues: link [here](https://github.com/facebook/react-native/issues).

Also, there is a list of open source apps developed with React Native where we can take a look to the code and get some ideas: link [here](https://github.com/ReactNativeNews/React-Native-Apps).


***


This was created from the corresponding [issue](https://github.com/Arquisoft/radarin_en2b/issues/45).