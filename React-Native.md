# Environment Setup
## IDE Setup
1. Download Atom
1. Install nuclide (Atom -> Preference -> Settings -> install)

# Libraries
Expo CLI
`npm i -g expo-cli`


# Expo
Login `expo login`

# Images
Add image using default size
```JavaScript
<Image
  style={{flex:1, height: undefined, width: undefined}}
  source={require('../../../assets/images/onboarding-how-it-works.png')}
  resizeMode="contain"
/>
```

Turn opaque when image is selected
```JavaScript
<TouchableOpacity style={{flex: 1, height: undefined, width: undefined}} onPress={this.onPress} >          
    <Image
        style={{flex: 1, height: undefined, width: undefined}}
        source={{ uri: this.props.imgUrl }}
         resizeMode="contain" />
</TouchableOpacity>
```

Install firebase module `npm i --save firebase`


# Useful links
* Google Map: https://medium.com/nycdev/create-a-react-native-app-with-google-map-using-expo-io-68041252023d
* React Forms: https://github.com/asmyk/react-universal-forms-example
* React Native Firebase Authentication: https://medium.com/react-native-training/react-native-firebase-authentication-7652e1d2c8a2
