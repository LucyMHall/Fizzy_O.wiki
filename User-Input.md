# User Input

Create a text input field

```
import React, { Component } from 'react';
import { TextInput } from 'react-native';

export default class UselessTextInput extends Component {
  constructor(props) {
    super(props);
    this.state = { text: 'Useless Placeholder' };
  }

  render() {
    return (
      <TextInput
        style={{height: 40, borderColor: 'gray', borderWidth: 1}}
        onChangeText={(text) => this.setState({text})}
        value={this.state.text}
      />
    );
  }
}
```
# React Native Input Prompt

A cross-platform input prompt component for React Native

## Installation
`npm install --save react-native-input-prompt`

[React Native Input Prompt](https://www.npmjs.com/package/react-native-input-prompt)
