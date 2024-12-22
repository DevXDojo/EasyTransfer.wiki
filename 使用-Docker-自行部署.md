1. 克隆本项目：

   ```shell
   git clone https://github.com/WCY-dt/EasyTransfer.git
   cd EasyTransfer
   ```

2. 对于信令服务器，在项目根目录下运行：

   ```shell
   docker build -t server-image -f ./Dockerfile .
   docker run -d -p 3000:3000 server-image
   ```

   您可以根据需要修改暴露的端口号。

3. 修改客户端代码中的信令服务器地址。在 [`./client/.env.production`](https://github.com/WCY-dt/EasyTransfer/tree/main/client/.env.production) 中修改 `VITE_SIGNAL_SERVER_URL` 为您刚刚部署的信令服务器地址。

4. 修改客户端代码中的 STUN 和 TURN 服务器地址。如果您额外部署了 STUN 和 TURN 服务器，您可以在 [`https://github.com/WCY-dt/EasyTransfer/tree/main/client/src/stores/connect.js`](./client/src/stores/setting.ts) 中修改 `iceServers` 为您自己的 STUN 和 TURN 服务器地址。

5. 对于客户端网页，运行：

   ```shell
   cd client
   docker build -t client-image -f ./Dockerfile .
   docker run -d -p 80:80 client-image
   ```

   您可以根据需要修改暴露的端口号。