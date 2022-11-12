# How to setup your OBS WebSocket

[OBS WebSocket](#obs-websocket)  
[Ngrok](#ngrok)  
[IRL Link](#irl-link)  

## OBS WebSocket

If you have an OBS Studio version above 28.0.0 then the websocket plugin is already included in your OBS Studio.

If not, please get the latest [OBS WebSocket](https://github.com/obsproject/obs-websocket/releases) version.
    
- In the "Tools" menu you should have the “obs-websocket Settings” submenu available

<img width="503" alt="image" src="https://user-images.githubusercontent.com/63884731/201300060-a0459283-c907-48cb-84bb-d3d644bf0106.png">

- It will open a pop-up window:
    1. Enable the websocket please check the box "Enable WebSocket Server".
    2. Click on "Show Connect Info"
    3. Here is the password you need to put into the IRL Link OBS settings.
    4. (optional) If your OBS Studio is on the same network as your phone with IRL Link you can use the Server IP provided. If not please continue to the [next step](#ngrok).
    
<img width="505" alt="image" src="https://user-images.githubusercontent.com/63884731/201300298-64c7a82e-a624-479b-958a-75caa3982d34.png">
<img width="335" alt="image" src="https://user-images.githubusercontent.com/63884731/201300383-6c4731b0-45f2-453a-acd1-37c132f3c6fd.png">


## Ngrok

To interact with your OBS **remotely** you will need to expose your OBS WebSocket to the public internet, this is why we will use ngrok. It has a free plan that will match most of your needs.

- Create an account and stick to the free plan
- Download [Ngrok](https://ngrok.com/)
- Launch ngrok.exe
- Enter in the console:

```bash
ngrok http 4455
```

Now something like this should appear:

![Untitled 3](https://user-images.githubusercontent.com/63884731/171161071-f67e69c1-b488-4493-8468-4654508ec08e.png)

The only important thing for you is the forwarding https URL, we will use it in the next step.

**WARNING**: every time you start the ngrok http 4455 command, the forwarding URL will change (because we are using the free plan), so keep it in mind !

## IRL Link

- Go to the settings page and turn on the OBS connection.
- Enter the https URL that ngrok gave you as the Websocket URL.
- If you have a password on your OBS WebSocket then specify it in the password textfield.

<img src="https://user-images.githubusercontent.com/63884731/171161108-ae7f9e59-9605-4478-b451-4ae7aab9277c.jpg" alt="screenshot settings" width="250"/>

- Press Save and go back to the home.

You should now see the OBS tab at the top.

<img width="250" alt="image" src="https://user-images.githubusercontent.com/63884731/201466002-fc7ee305-9181-45ea-b6c7-2811cdbffc89.jpg">

Enjoy 😊