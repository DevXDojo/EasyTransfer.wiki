Glitch only supports Node.js 16, while the Client uses Node.js 22. To avoid installing two different versions of Node.js locally, it is recommended that you deploy a development signaling server on Glitch. You can set its address in [./client/.env.development](https://github.com/WCY-dt/EasyTransfer/blob/main/client/.env.development).

You can start the Client in the `client` folder:

```shell
cd client
npm run dev
```

Visit the address that the command prompt gives to preview.

After you make changes to the code, don't forget to lint and format:

```shell
npm run lint
npm run format
```
