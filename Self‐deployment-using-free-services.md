1. [Fork](https://github.com/WCY-dt/EasyTransfer/fork) this project.

2. Click the button below to import the entire project into [glitch](https://glitch.com/).

   [![Remix on Glitch](https://cdn.glitch.com/2703baf2-b643-4da7-ab91-7ee2a2d00b5b%2Fremix-button.svg)](https://glitch.com/edit/#!/import/github/WCY-dt/EasyTransfer)

3. The changes you may need to make to the code include:

   - **IceServers**: modify `iceServers` in [`./client/src/const.ts`](https://github.com/WCY-dt/EasyTransfer/tree/main/client/src/const.ts) to your own STUN and TURN server addresses;
   - **SignalServerUrl**: modify `VITE_SIGNAL_SERVER_URL` in [`./client/.env.production`](https://github.com/WCY-dt/EasyTransfer/tree/main/client/.env.production) to your own signaling server address;
   - You may also need to modify `VITE_SIGNAL_SERVER_URL` in [`./client/.env.development`](https://github.com/WCY-dt/EasyTransfer/tree/main/client/.env.development) to use a different signaling server address in the development environment to avoid conflicts with the production environment.

4. Open GitHub Pages and select the `gh-pages` branch as the source. GitHub Actions will automatically build and deploy.