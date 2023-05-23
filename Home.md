Welcome to the UFriends wiki!

## Contents

[1. Introduction](#introduction) 

[2. Stack](#stack) 

[3. How to use](#how_to_use) 


## Introduction
U-Friends is a psychological counseling chatbot that can be next to you like a friend when you are bored, lonely, or need a place to lean on
![ui](https://user-images.githubusercontent.com/86233382/207616730-d52070e0-ac06-473e-9406-87a8fc03fcb1.png)

## Stack
### 2-1. Server

**Getting Started with Create React App**
- This project was bootstrapped with [CreateReactApp](https://github.com/facebook/create-react-app).

**Available Scripts**
- In the project directory, you can run:

#### `npm start`
Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

#### `npm test`
Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

#### `npm run build`
Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

#### `npm run eject`
**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

#### Learn More
- You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).
- To learn React, check out the [React documentation](https://reactjs.org/).

#### Code Splitting
- This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

#### Analyzing the Bundle Size
- This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

#### Making a Progressive Web App
- This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

#### Advanced Configuration
- This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

#### Deployment
- This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

#### `npm run build` fails to minify
- This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

### 2-2. Chatbot
<img width="727" alt="챗봇" src="https://user-images.githubusercontent.com/86233382/207616311-fce6cd40-ea95-4d48-bcff-9cb3759e9ac9.png">

#### Dataset
- AI hub 감성대화 말뭉치 

#### Model
- [hugging face URL](https://huggingface.co/jhgan/ko-sroberta-multitask)

#### dependency
- python == 3.8
- sentence-transformers == 2.2.2

#### How to train
##### 1. install requirements.txt
- command
    ```
    pip install -r requirement.txt
    ```
##### 2. train the model
* Linux / Colab
    ```
    !CUDA_VISIBLE_DEVICES=0 python 3-BERGPT.py --gpus 1 --train
    ```
* MacOS
    ```
    python 3-BERGPT.py --train
    ```
#### How to use
* Linux / Colab
    ```
    !CUDA_VISIBLE_DEVICES=0 python 3-BERGPT.py --gpus 1 --chat
    ```
* MacOS
    ```
    python 3-BERGPT.py --chat
    ```
### 2-3. Game

![image](https://user-images.githubusercontent.com/88706217/207633389-2cd9e10c-b6d7-476b-aa40-881e7b81f3eb.png)

#### Keys available
- Space : script skip
- Left Mouse Click : Walk
- Right Mouse Click : Run

#### Model
- UnityChan
- House Interior
- Lo-Fi Music
- Footsteps
...

#### Font
- DungGeunMo TTF

#### Package
- yarn spinner == 2.2.3


## How to use

