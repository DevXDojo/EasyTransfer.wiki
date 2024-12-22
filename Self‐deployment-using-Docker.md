1. Clone this project:

   ```shell
   git clone https://github.com/WCY-dt/EasyTransfer.git
   cd EasyTransfer
   ```

2. For the signaling server, run in the project root directory:

   ```shell
   docker build -t server-image -f ./Dockerfile .
   docker run -d -p 3000:3000 server-image
   ```

   You can modify the exposed port number as needed.

3. Modify the signaling server address in the client code. In [`./client/.env.production`](https://github.com/WCY-dt/EasyTransfer/tree/main/client/.env.production), modify `VITE_SIGNAL_SERVER_URL` to the signaling server address you just deployed.

4. Modify the STUN and TURN server addresses in the client code. If you have additionally deployed STUN and TURN servers, you can modify `iceServers` in [`./client/src/stores/connect.js`](https://github.com/WCY-dt/EasyTransfer/tree/main/client/src/stores/setting.ts) to your own STUN and TURN server addresses.

5. For the client web page, run:

   ```shell
   cd client
   docker build -t client-image -f ./Dockerfile .
   docker run -d -p 80:80 client-image
   ```

   You can modify the exposed port number as needed.