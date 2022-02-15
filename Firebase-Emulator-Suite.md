# Website

- https://firebase.google.com/docs/emulator-suite

# Install

## Install firebase-tools

```bash
npm install --save-dev --save-exact firebase-tools
```

## Root folder

### .firebaserc

```json
{}
```

### firebase.json

```json
{
  "emulators": {
    "auth": {
      "port": 9099
    },
    "firestore": {
      "port": 8080
    },
    "ui": {
      "enabled": true
    }
  }
}
```

### .gitignore

```
# Firebase
firebase-debug.log
firestore-debug.log
ui-debug.log
```

### package.json

```json
"scripts": {
    "--- emulators ---": "",
    "emulators:start-demo": "firebase emulators:start --project demo-1"
 }

```
