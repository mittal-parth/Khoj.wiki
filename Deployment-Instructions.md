Instructions to deploy the backend.

> The assumption is that you have a VM provisioned and available.

1. Clone the repo.

```
git clone https://github.com/ayush4345/Khoj.git
cd Khoj/backend
```

2. Install npm and node

```
sudo apt update
sudo apt install -y nodejs npm
```

3. Install ngrok (if we continue using this, otherwise update to use nginx)

```bash
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
  | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null \
  && echo "deb https://ngrok-agent.s3.amazonaws.com bookworm main" \
  | sudo tee /etc/apt/sources.list.d/ngrok.list \
  && sudo apt update \
  && sudo apt install ngrok
```

4. Add ngrok token

`ngrok config add-authtoken <token>`

5. Start the server

`npm start`

6. Expose the ngrok tunnel

`ngrok http 3000`