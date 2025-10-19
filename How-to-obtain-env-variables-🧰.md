This guide walks through the steps of obtaining multiple keys from different providers, to run the application.

## Frontend 📱 

### Default variables

These variables are optional to be set and default to a given value otherwise. 

```bash
VITE_ENABLE_HUNT_FILTERING=false # Filters out hunts that contain the word test (case insensitive) in the Hunt Name or Description. Default false
VITE_MAX_CLUE_ATTEMPTS=6 # Max number of attempts allowed to solve a clue. Default 6.
VITE_ENABLED_CHAINS=base,moonbeam,flow,assetHub # Enable / disable chains for a given deployment. By default all chains are enabled.
```

### Other variables 

```bash
VITE_PUBLIC_THIRDWEB_CLIENT_ID= # Third web wallet client / project ID
VITE_PUBLIC_HUDDLE_PROJECT_ID= # Huddle01 project ID used for realtime video calls
VITE_PUBLIC_BASE_CONTRACT_ADDRESS= # Address of the contract deployed on Base Sepolia
VITE_PUBLIC_ASSET_HUB_CONTRACT_ADDRESS= # Address of the contract deployed on Asset Hub
VITE_PUBLIC_MOONBASE_ALPHA_CONTRACT_ADDRESS= # Address of the contract deployed on Moonbase Alpha
VITE_PUBLIC_FLOW_CONTRACT_ADDRESS= # Address of the contract deployed on Flow
VITE_PUBLIC_BACKEND_URL=http://localhost:8000 # Backend URL. For local testing, set to http://localhost:8000
```

#### ThirdWeb Client ID

- [Thirdweb](https://thirdweb.com/) is used for social wallets in our application. Obtain the Client ID by follow [this guide](https://portal.thirdweb.com/account/api-keys). This is used as a project identifier by Thirdweb. We don't need the Secret Key. 
- Once obtained, store this in the `VITE_PUBLIC_THIRDWEB_CLIENT_ID` variable.

#### Contract Addresses

- Any variable ending with `_CONTRACT_ADDRESS` is the address of the Khoj contract deployed on that particular chain.
- Step to obtain that remain same for all chains, except for changing the chain while deploying. 
- You can deploy the KhojNFT contract and then the Khoj contract (both under the [contracts/src dir](https://github.com/mittal-parth/Khoj/tree/main/contracts/src)). The deployed address can then be added here. 
- You can deploy the contract using your preferred method. If you are new, [Remix](https://remix-ide.readthedocs.io/en/latest/create_deploy.html) is preferred. 
- **Note**: It is not important to have all contracts deployed. Anyone will suffice.
- For testing, the following addresses can be used, unless you have made changes to the contract itself and have to deploy a new one:

```bash
VITE_PUBLIC_BASE_CONTRACT_ADDRESS=0xd53291977A2A4c2E7837edE646080D56490Aceb8
VITE_PUBLIC_ASSET_HUB_CONTRACT_ADDRESS=0x51D270fcB8FaAB54B574df93deB5395ea61E8a26
VITE_PUBLIC_MOONBASE_ALPHA_CONTRACT_ADDRESS=0x9E7f33158e59FE51F7122EeD44542d2ef3320625
VITE_PUBLIC_FLOW_CONTRACT_ADDRESS=0x0C62bcC5e5167ACB11CcfFE8CF58853625f94CF6
```

#### Huddle01 Project ID

- **Note**: Only needed for video calls within the hunt. If you don't want to test that, this key isn't required. It does not hamper the usual flow of the hunt.
- [Huddle01](https://docs.huddle01.com/docs) is used for realtime video calls in the game. Similar to Thirdweb, it also needs a project ID. - Follow [this guide](https://docs.huddle01.com/docs/api-keys) to obtain API keys. We only need the Project ID on the frontend (the backend will need the API key, so hold on to that). 
- Copy the project ID and set it in `VITE_PUBLIC_HUDDLE_PROJECT_ID`

## Backend 👩🏼‍💻 

### Default Variables 

```bash
PORT=8000 # Port to run the Express server on. Default 8000
MAX_DISTANCE_IN_METERS=60 # Adjustable proximity radius for clue verification. Default 60
```

### Other variables

#### Huddle01 

- **Note**: Only needed for video calls within the hunt. If you don't want to test that, this key isn't required. It does not hamper the usual flow of the hunt.
- Follow [Huddle01 Project ID](#huddle01-project-id) section to obtain the project ID.
- From the same Huddle dev dashboard, obtain the API key and set it in `HUDDLE_API_KEY`. 
- The reason we need the Huddle Project ID on both the client and server is because Huddle01 has a client and server SDK. You can [read more here](https://docs.huddle01.com/docs/concepts).

#### Lit Protocol

- [Lit Protocol](https://www.litprotocol.com/) is used for clue encryption and decryption. 
- Create a burner wallet using [`create-wallet.js` script](https://github.com/mittal-parth/Khoj/blob/main/backend/scripts/create-wallet.js). Run it using `node create-wallet.js`. 
- It will output a wallet address and its private key.
- Head to the [Lit Faucet](https://chronicle-yellowstone-faucet.getlit.dev/) to obtain some tokens with the above burner wallet public address pasted here. 
- Update the `LIT_WALLET_PUBLIC_ADDRESS` with the public burner wallet address.
- Update the `LIT_WALLET_PRIVATE_KEY` with the private key of the burner wallet.

#### Pinata 

- **Note**: This is only required if you intend to create new hunts, otherwise this can be skipped.
- [Pinata](https://pinata.cloud/) is used for storing clue metadata on IPFS.
- Follow [this guide by Pinata](https://knowledge.pinata.cloud/en/articles/6191471-how-to-create-an-pinata-api-key) to obtain the keys. 
- Update the `PINATA_JWT` and `PINATA_GATEWAY` variables.

#### Gemini API Key

- **Note**: This is needed to load the clues or test playing the hunt. If you intend to only see hunts and register for them, this can be ignored.
- Google Gemini is used for AI generated clues.
- Follow [this guide](https://ai.google.dev/gemini-api/docs/api-key) to obtain a key from Google Cloud Console.
- Update the `GEMINI_API_KEY` thereafter.

#### Sign Protocol

- [Sign Protocol](https://docs.sign.global/) forms the backbone of our clue progress tracking and leaderboard using attestations. It is needed if you intend to test playing hunts. 
- Create a burner wallet similar to that of [Lit Protocol](#lit-protocol) section. If you have already created one for Lit, the same can be used here as well.
- Add some test net tokens on Optimism Sepolia for this wallet.
- With this, you can update the `SIGN_WALLET_PUBLIC_ADDRESS` and `SIGN_WALLET_PRIVATE_KEY`. They can be same as `LIT_WALLET_PUBLIC_ADDRESS` and `LIT_WALLET_PRIVATE_KEY` respectively.
- Head to [https://developer.sign.global/](https://developer.sign.global/) to obtain the `SIGN_API_KEY`. 
- Buy some credits (0.5 USD will suffice for 50 credits, which is more than enough). If you don't have enough tokens, request the maintainers. There is no guarantee but they might be able to help.
- Run the [`create-schema`](https://github.com/mittal-parth/Khoj/blob/main/backend/scripts/create-schema.js) script once to get the `SIGN_SCHEMA_ID`. This is only required to be run once.

----

If you have come this far, then you are all set. Well done! 😄 