Use the following script:

```bash
#!/bin/bash

# 1. Clone the repo
git clone https://github.com/ayush4345/Khoj.git
cd Khoj/backend || exit 1

# 2. Install Node.js and npm
sudo apt update
sudo apt install -y nodejs npm

# 3. Install ngrok
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
  | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null \
  && echo "deb https://ngrok-agent.s3.amazonaws.com bookworm main" \
  | sudo tee /etc/apt/sources.list.d/ngrok.list \
  && sudo apt update \
  && sudo apt install -y ngrok

# 4. Configure ngrok auth token
echo "Enter your ngrok auth token:"
read -r NGROK_TOKEN
ngrok config add-authtoken "$NGROK_TOKEN"

# 5. Prompt to create .env file
echo "Creating .env file..."
echo "Please paste your environment variables below. Press CTRL+D when done."
cat > .env

# 6. Install dependencies
npm install

# 7. Install pm2 and start the app
sudo npm install -g pm2
pm2 start npm --name khoj-backend -- start

# 8. Start ngrok tunnel on port 8000
pm2 start "ngrok http 8000" --name ngrok-tunnel

# 9. Wait and fetch tunnel URL
echo "Waiting for ngrok to initialize..."
sleep 5
NGROK_URL=$(curl -s http://localhost:4040/api/tunnels | grep -o 'https://[^"]*')
echo "✅ Ngrok tunnel is live at: $NGROK_URL"
echo "$NGROK_URL" > tunnel_url.txt

# 10. Save pm2 process list to restart on reboot
pm2 save
pm2 startup | sudo bash

echo "✅ Deployment complete."

# To check pm2 processes
# pm2 list
# pm2 logs khoj-backend

# To stop
# pm2 stop all
# pm2 stop <app_name_or_id>
# pm2 delete <app_name_or_id>
```