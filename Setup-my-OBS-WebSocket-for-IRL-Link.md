# How to setup your OBS WebSocket

[OBS WebSocket](#obs-websocket)  
[Ngrok](#ngrok)  
[IRL Link](#irl-link)  

## OBS WebSocket

- Download the 4.9.1 [OBS WebSocket](https://github.com/obsproject/obs-websocket/releases) version
    
![Untitled](https://user-images.githubusercontent.com/63884731/171160833-7e5aadc5-a3d9-47eb-9fad-346de09e9c85.png)
    
- After installing it, go on OBS in the Tools menu
- Now, you should have the “WebSockets Server Settings” submenu available

![Untitled 1](https://user-images.githubusercontent.com/63884731/171160983-52a16da2-94aa-46ef-ab47-f1f2eb361ab0.png)

- It will open a pop-up window, we will focus on the Server Port and the password.
    - Server Por: 4444 (it should be that by default)
    - it is highly recommended to setup a password, otherwise, anyone would be able to controll your OBS if you follow the next steps of this tutorial.
    
![Untitled 2](https://user-images.githubusercontent.com/63884731/171161021-9e5562fa-f3d7-4119-8612-50d3860e6783.png)


## Ngrok

To interact with your OBS **remotely** you will need to expose your OBS WebSocket to the public internet, this is why we will use ngrok. It has a free plan that will match most of your needs.

- Create an account and stick to the free plan
- Download [Ngrok](https://ngrok.com/)
- Launch ngrok.exe
- Enter in the console:

```bash
ngrok http 4444
```

Now something like this should appear:

![Untitled 3](https://user-images.githubusercontent.com/63884731/171161071-f67e69c1-b488-4493-8468-4654508ec08e.png)

The only important thing for you is the forwarding https URL, we will use it in the next step.

**WARNING**: every time you start the ngrok http 4444 command, the forwarding URL will change (because we are using the free plan), so keep it in mind !

## IRL Link

- Go to the settings page and turn on the OBS connection.
- Enter the https URL that ngrok gave you as the Websocket URL.
- If you have a password on your OBS WebSocket then specify it in the password textfield.

<img src="https://user-images.githubusercontent.com/63884731/171161108-ae7f9e59-9605-4478-b451-4ae7aab9277c.jpg" alt="screenshot settings" width="250"/>

- Press Save and go back to the home.

You should now see the OBS tab at the top.

Enjoy 😊