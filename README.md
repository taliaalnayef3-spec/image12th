# Discord Activities & Tutorials Guide Agent

Discord developer documentation project

## How to run

Open `Discord_Activities_Agent_Full.ipynb` in Google Colab, select a GPU runtime (T4 recommended), and run the cells in order. Ollama runs inside Colab; no API key is required. Save the executed notebook with its outputs.

## 1. Chunking method

Heading-based chunks retain the topic of each section. Longer sections are split into 1,800-character chunks with 200 characters of overlap using `RecursiveCharacterTextSplitter`. Each chunk includes its page title and heading. Overlap reduces the loss of context at chunk boundaries.

## 2. Chunk cleaning

YAML frontmatter is removed after extracting the title. Import lines, MDX comments and JSX layout tags are stripped. Readable component titles and descriptions, link labels, image alt text, tables and fenced code are retained. Link destinations are removed to reduce URL noise. Source paths are saved as metadata.

The collection contains `developers/activities/**/*.mdx`, `developers/tutorials/*.mdx` and `developers/topics/opcodes-and-status-codes.mdx`. The last file is included for the required Invalid Shard question.

## 3. Embedding model

Ollama `nomic-embed-text`, the same embedding model as the lab, is used to represent text semantically.

## 4. Vector database and distance metric

FAISS with L2-normalized vectors and squared Euclidean (L2) distance. On unit vectors, squared L2 distance equals `2 - 2 * cosine_similarity`, so it produces the same ranking as cosine similarity. The 32 nearest candidates and exact keyword matches are reranked using relevant keywords, then up to four distinct sections are returned. Short sections are expanded to retain surrounding context.

## 5. Sample questions and retrieved context

Repository revision: `6f72f0333fc723a1c2951a1c21df3d64532897de`  
Pages: 19 | Chunks: 314 | Embedding dimensions: 768

- Docs only: Content Security Policy and Invalid Shard.
- Time only: today's date.
- Both tools: Linked Roles followed by tutorial `.env` variables and today's date (same thread).
- No tool: a greeting.

### My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?

````text
Source: developers/activities/development-guides/networking.mdx
Distance: 0.4712
[Networking]
Using External Resources
Activities in Discord are "sandboxed" via a Discord proxy. This is done to hide the users' IP addresses as well as block URLs from known malicious endpoints. To achieve this, the Discord Developer Portal has a section for configuring URL Mappings for your application.

One edge-case of URL mappings is that third-party NPM modules or other resources may reference external (non-sandboxed) urls.

For example, if your application has an npm module that attempts to make an http request to https://foo.library.com, the request will fail with a `blocked:csp` error.

To get around this limitation there are several options to consider:

- Fork the library (to use mapped urls)
- Utilize a post-install utility such as patch-package
- Use our Embedded App SDK's `patchUrlMappings` API

In the above scenario, we recommend using the `patchUrlMappings` API, as it will allow a smooth transition from the non-sandboxed dev environment to the production environment.

This method call takes an array of "mappings" which will transform any external network requests to the mappings you've defined.

See the example below:

- In this example, imagine you have a third-party library which makes an HTTP request to foo.com
- In the developer portal, create a mapping like this: `/foo` -> `foo.com`
- Then in your code, when initializing the SDK, you will make a function call.

```javascript
import {patchUrlMappings} from '@discord/embedded-app-sdk';
const isProd = process.env.NODE_ENV === 'production'; // Actual dev/prod env check may vary for you

async function setupApp() {
  if (isProd) {
    patchUrlMappings([{prefix: '/foo', target: 'foo.com'}]);
  }
  // start app initialization after this....
}
```

Note: `patchUrlMappings` is modifying your browser's `fetch`, `WebSocket`, and `XMLHttpRequest.prototype.open` global variables. Depending on the library, you may see side effects from using this helper function. It should be used only when necessary.

---

---

Source: developers/activities/development-guides/local-development.mdx
Distance: 0.4542
[Local Development]
URL Mapping
Activities in Discord are "sandboxed" via a Discord proxy. This is done to hide the users' IP addresses, your application's IP addresses, and to block URLs from known malicious endpoints. As an application owner, you can configure the proxy to allow network requests to external endpoints.

Because your application is "sandboxed", it will be unable to make network requests to external URLs. Let's say you want request `https://some-api.com`. To enable reaching this url from inside your application, you will create a new url mapping, with the `PREFIX` set to
`/api` and `TARGET` set to `some-api.com`. Now you can make requests to `/api` from inside of your application, which will be forwarded, via Discord's proxy to `some-api.com`.

---

Source: developers/activities/building-an-activity.mdx
Distance: 0.4394
[Building Your First Activity in Discord]
Calling external resources from your activity
Before we call your backend activity server, we need to be aware of the Discord proxy and understand how to avoid any Content Security Policy (CSP) issues.

Learn more about this topic in the guides for Constructing a Full URL and Using External Resources.

---

Source: developers/activities/building-an-activity.mdx
Distance: 0.6493
[Building Your First Activity in Discord]
Set up your Activity URL Mapping
Because Activities are in a sandbox environment and go through the Discord proxy, you'll need to add a public URL mapping to serve your application and make external requests in your Activity. Since we're developing locally, we'll use the public endpoint we just set up.

Back in your app's settings, click on the **URL Mappings** page under **Activities** on the left-hand sidebar. Enter the URL you generated from `cloudflared` in the previous step.

Configuring your URL Mapping

| PREFIX | TARGET                                  |
|--------|-----------------------------------------|
| `/`    | `funky-jogging-bunny.trycloudflare.com` |

Read details about URL Mapping in the development guide.

Related image references (CLIP):
Image: images/tutorials/linked-roles-verify-endpoint.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3510
Image: images/tutorials/linked-roles-connected.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3507
````

### What is the Gateway Close Event code for Invalid Shard, and can you reconnect?

````text
Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.3604
[Opcodes and Status Codes]
Gateway Close Event Codes
In order to prevent broken reconnect loops, you should consider some close codes as a signal to stop reconnecting. This can be because your token expired, or your identification is invalid. This table explains what the application defined close codes for the gateway are, and which close codes you should not attempt to reconnect.

| Code | Description           | Explanation                                                                                                                                                                                                                                  | Reconnect |
|------|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| 4000 | Unknown error         | We're not sure what went wrong. Try reconnecting?                                                                                                                                                                                            | true      |
| 4001 | Unknown opcode        | You sent an invalid Gateway opcode or an invalid payload for an opcode. Don't do that!                                                                                | true      |
| 4002 | Decode error          | You sent an invalid payload to Discord. Don't do that!                                                                                                                                          | true      |
| 4003 | Not authenticated     | You sent us a payload prior to identifying, or this session has been invalidated.                                                                                                                  | true      |
| 4004 | Authentication failed | The account token sent with your identify payload is incorrect.                                                                                                                                | false     |
| 4005 | Already authenticated | You sent more than one identify payload. Don't do that!                                                                                                                                                                                      | true      |
| 4007 | Invalid `seq`         | The sequence sent when resuming the session was invalid. Reconnect and start a new session.                                                                                                      | true      |
| 4008 | Rate limited          | Woah nelly! You're sending payloads to us too quickly. Slow it down! You will be disconnected on receiving this.                                                                                                                             | true      |
| 4009 | Session timed out     | Your session timed out. Reconnect and start a new one.                                                                                                                                                                                       | true      |
| 4010 | Invalid shard         | You sent us an invalid shard when identifying.                                                                                                                                                        | false     |
| 4011 | Sharding required     | The session would have handled too many guilds - you are required to shard your connection in order to connect.                                                                                       | false     |
| 4012 | Invalid API version   | You sent an invalid version for the gateway.                                                                                                                                                                                                 | false     |
| 4013 | Invalid intent(s)     | You sent an invalid intent for a Gateway Intent. You may have incorrectly calculated the bitwise value.                                                                                        | false     |
| 4014 | Disallowed intent(s)  | You sent a disallowed intent for a Gateway Intent. You may have tried to specify an intent that you have not enabled or are not approved for. | false     |

---

Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.5763
[Opcodes and Status Codes]
Gateway
All gateway events in Discord are tagged with an opcode that denotes the payload type. Your connection to our gateway may also sometimes close. When it does, you will receive a close code that tells you what happened.

---

Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.6093
[Opcodes and Status Codes]
Voice Close Event Codes
| 4014 | Disconnected                  | Disconnect individual client (you were kicked, the main gateway session was dropped, etc.). Should not reconnect.                                                                                                                                                                                                |
| 4015 | Voice server crashed          | The server crashed. Our bad! Try resuming.                                                                                                                                                                                                     |
| 4016 | Unknown encryption mode       | We didn't recognize your encryption.                                                                                                                                                                                              |
| 4017 | E2EE/DAVE protocol required   | This channel requires a client supporting E2EE via the DAVE Protocol                                                                                                                                                                 |
| 4020 | Bad request                   | You sent a malformed request                                                                                                                                                                                                                                                                                     |

---

Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.6517
[Opcodes and Status Codes]
RPC Close Event Codes
| Code | Name              | Description                                                               |
|------|-------------------|---------------------------------------------------------------------------|
| 4000 | Invalid client ID | You connected to the RPC server with an invalid client ID.                |
| 4001 | Invalid origin    | You connected to the RPC server with an invalid origin.                   |
| 4002 | Rate limited      | You are being rate limited.                                               |
| 4003 | Token revoked     | The OAuth2 token associated with a connection was revoked, get a new one! |
| 4004 | Invalid version   | The RPC Server version specified in the connection string was not valid.  |
| 4005 | Invalid encoding  | The encoding specified in the connection string was not valid.            |

Related image references (CLIP):
Image: images/activities/enable-activities.png | Source: developers/activities/building-an-activity.mdx | Similarity: 0.2853
Image: images/tutorials/linked-roles-verify-endpoint.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.2832
````

### What are Linked Roles in Discord?

````text
Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.3499
[Configuring App Metadata for Linked Roles]
Introduction
Linked roles are a type of role in Discord that requires a user to connect to 3rd-party services and meet defined criteria. A role's criteria could just include the user connecting to that service, but it's often more narrow—like having a verified account, having certain stats, or having more than a certain number of followers.

Apps can define their own role connection metadata, which admins can use to configure linked roles in servers where that app is installed. Apps must also set up an OAuth2 flow to allow users to authenticate and grant the required `role_connections.write` scope.

This tutorial walks through building a Discord app in JavaScript with linked roles support.

All of the sample code used in this tutorial can be found in the `linked-roles-sample` GitHub repo

---

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.4344
[Configuring App Metadata for Linked Roles]
Acquiring the role
To acquire your newly created role, click the server name in the upper left corner of the screen, and select `Linked Roles`. Click on your role, and it will present the opportunity to connect your account.

When you connect your account, one of the scopes requested in the OAuth flow is `role_connections.write`, which is required for an app to update a user's role connection information.

Connect accounts

Click on the linked role criteria. This should lead to the Discord OAuth2 consent screen. Click `Authorize`, and then return to Discord. 

Consent Dialog

After returning to Discord, you should see your account granted the linked role.

Connected

Finally, create a new private channel, and add the new linked role.

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.5227
[Configuring App Metadata for Linked Roles]
Creating the linked role
To try out the app, we'll create a linked role in a server where you have admin permissions. Open up the **Server Settings**, select **Roles**, and click on `Create Role`.

Give the role a name, save it, then click on `Links`. Click the `Add requirement` button, and you should see your bot in the list of available Apps. Click on it, and you will see a setup screen where you can configure specific criteria for your role.

Verification Setup

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.5647
[Configuring App Metadata for Linked Roles]
Registering your metadata schema
As a one-time step, you must tell Discord which metadata fields you are going to allow admins to use for linked roles associated with your app.

To configure connection metadata for your app, you'll call the PUT /users/@me/applications/&lt;application_id&gt;/role-connection method with application connection role metadata. In the sample app, this is handled in `src/register.js`, and can be run via the command line.

Go back to Glitch, click the **terminal** tab, and run the following command:

```
$ node src/register.js
```

Register Metadata Schema

Related image references (CLIP):
Image: images/tutorials/linked-roles-connect-account.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3503
Image: images/tutorials/linked-roles-consent-dialog.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3447
````

### What are Linked Roles in Discord?
Give me the .env variables needed for that tutorial, with a comment header containing today's date.

````text
Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.4074
[Configuring App Metadata for Linked Roles]
Configure your app
There's already some code in your `server.js` file, but you’ll need your app’s token and ID to make requests. All of your credentials can be stored directly in the `.env` file.

It bears repeating that you should never check any credentials or secrets into source control. The getting started project's `.gitignore` comes pre-loaded with `.env` to prevent it.

First, copy your bot user’s token from earlier and paste it in the `DISCORD_TOKEN` variable in your `.env` file.

Next, navigate to your app settings in the developer portal, and navigate to OAuth2 -> General. Copy the Client ID and Client Secret for your application, and paste the values as `DISCORD_CLIENT_ID` and `DISCORD_CLIENT_SECRET` in your `.env`. 

Configure OAuth2

Now, we need to set the Redirect URL that will be used for our OAuth2 flow. Go back to Glitch, and click the `Share` button for your project. Copy the public live URL for your app:

Glitch Share

Go back to the OAuth2 -> General tab in the Discord developer portal, and add a new redirect for your app using the Glitch URL and the `/discord-oauth-callback` route. Copy this URL, then paste it as `DISCORD_REDIRECT_URI` in your `.env`. 

Go to the General Information tab in the developer portal, and scroll down to the `Linked Roles Verification Url` field. Paste the base URL to your Glitch app, add the `/linked-role` route, then save.

For the Glitch project used in the screenshots, the verification URL would be `https://adjoining-crawling-yamamomo.glitch.me/linked-role`

Verify endpoint

Finally, to generate a unique cookie secret, go back to Glitch, and click on the `Terminal` tab. Run the following commands:

```
$ node
crypto.randomUUID()
```

Copy the randomly generated UUID, and paste it into your `.env` as `COOKIE_SECRET`. Your `.env` should look something like this:

```
DISCORD_CLIENT_ID: <your OAuth2 client Id>
DISCORD_CLIENT_SECRET: <your OAuth2 client secret>
DISCORD_TOKEN: <your bot token>
DISCORD_REDIRECT_URI: https://<your-project-name>.glitch.me/discord-oauth-callback
COOKIE_SECRET: <random generated UUID>
```

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.5851
[Configuring App Metadata for Linked Roles]
Project structure
All of the files for the project are on the left-hand side. Here's a quick glimpse at the structure:

```
├── assets     -> images used in this tutorial
├── src
├──├── config.js  -> Parsing of local configuration
├──├── discord.js -> Discord specific auth & API wrapper
├──├── register.js -> Tool to register the metadata schema
├──├── server.js  -> Main entry point for the application
├──├── storage.js -> Provider for storing OAuth2 tokens
├── .env -> your credentials and IDs
├── .gitignore
├── package.json
└── README.md
```

---

Source: developers/tutorials/developing-a-user-installable-app.mdx
Distance: 0.6184
[Developing A User-Installable App]
Fetching app credentials
While we're in your app's settings, we'll want to get a few sensitive values for your app, like its token and ID.

Your token is used to authorize API requests and carry your app's permissions, so they are *highly* sensitive. Make sure to never share your token or check it into any kind of version control.

Back in your project folder, rename the `.env.sample` file to `.env`. `.env` is where we'll store all of your app's credentials.

We'll need three values from your app's settings for your `.env` file:

- On the **General Information** page, copy the value for **Application ID**. In `.env`, replace `` with the ID you copied.
- Back on the **General Information** page, copy the value for **Public Key**, which is used to ensure HTTP requests are coming from Discord. In `.env`, replace `` with the value you copied.
- On the **Bot** page under **Token**, click "Reset Token" to generate a new bot token. In `.env`, replace `` with your new token.

Now that you have the credentials you need, we'll configure your app to support different installation contexts.

---

Source: developers/activities/building-an-activity.mdx
Distance: 0.6226
[Building Your First Activity in Discord]
Fetch Your OAuth2 Credentials
To use information related to a user (like their username) or a server (like the server's avatar), your app must be granted specific OAuth **scopes**.

For our sample app, we'll be requesting three scopes: `identify` to access basic information about a user, `guilds` to access basic information about the servers a user is in, and `applications.commands` to install commands. We'll request these later on in the guide, but a full list of scopes you can request is in the OAuth2 documentation.

When requesting scopes later on, you'll need to pass your app's OAuth2 identifiers. For now, we'll copy these identifiers into your project's environment file.

In the root of your project, there is an `example.env` file. From the root of your project, run the following to copy it into a new `.env` file:

```
cp example.env .env
```

**Secure Your Secrets**

Your `DISCORD_CLIENT_SECRET` and `DISCORD_BOT_TOKEN` are *highly* sensitive secrets. Never share either secrets or check them into any kind of version control.

Back in your app's settings, click on **OAuth2**:
1. **Client ID**: Copy the value for Client ID and add it to your `.env` file as **`VITE_CLIENT_ID`**. This is the public ID that Discord associates with your app, and is almost always the same as your App ID.
2. **Client Secret**: Copy the value for Client Secret and add it to your `.env` as **`DISCORD_CLIENT_SECRET`**. This is a private, sensitive identifier that your app will use to grant an OAuth2 `access_token`, and should never be shared or checked into version control.

**Why is there a VITE_ prefix before our Client ID?**

Prefixing the `CLIENT_ID` environment variable with `VITE_` makes it accessible to our client-side code. This security measure ensures that only the variables you intend to be accessible in the browser are available, and all other environment variables remain private. You can read details in the Vite documentation.

 Step 2 Checkpoint 

By the end of Step 2, make sure you have:
- Set up a placeholder Redirect URI
- Added your app's Client ID and Client Secret to your project's `.env` file.

Related image references (CLIP):
Image: images/tutorials/linked-roles-connect-account.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3334
Image: images/tutorials/linked-roles-consent-dialog.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3167
````

Time-only and greeting tests do not require document retrieval. The actual tool contexts for all agent turns are listed in section 7.

## 6. Agent and graph

The chat model is `qwen3:4b-instruct`. The agent uses `MessagesState`, `StateGraph`, `ToolNode`, `tools_condition` and `InMemorySaver`. Its required tools are: `search_discord_docs(query)` and `get_time(timezone)`. The default timezone is `Africa/Cairo`. A third tool `get_discord_status()` checks the live public API. `InMemorySaver` maintains short-term memory within the same thread. Clear document and time requests use explicit routing to the tools; other requests use model tool selection. Follow-up queries include the previous topic. Final answers use the current turn’s tool results.

![Agent graph](agent_graph.png)

## 7. Agent traces

### Test 1: My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?

Thread: `docs-1`  
Tool selection: PASS

Expected: search_discord_docs

**Tool calls**

- `search_discord_docs` — `{"query": "My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?"}`

**Tool results**

`search_discord_docs`

````text
Source: developers/activities/development-guides/networking.mdx
Distance: 0.4712
[Networking]
Using External Resources
Activities in Discord are "sandboxed" via a Discord proxy. This is done to hide the users' IP addresses as well as block URLs from known malicious endpoints. To achieve this, the Discord Developer Portal has a section for configuring URL Mappings for your application.

One edge-case of URL mappings is that third-party NPM modules or other resources may reference external (non-sandboxed) urls.

For example, if your application has an npm module that attempts to make an http request to https://foo.library.com, the request will fail with a `blocked:csp` error.

To get around this limitation there are several options to consider:

- Fork the library (to use mapped urls)
- Utilize a post-install utility such as patch-package
- Use our Embedded App SDK's `patchUrlMappings` API

In the above scenario, we recommend using the `patchUrlMappings` API, as it will allow a smooth transition from the non-sandboxed dev environment to the production environment.

This method call takes an array of "mappings" which will transform any external network requests to the mappings you've defined.

See the example below:

- In this example, imagine you have a third-party library which makes an HTTP request to foo.com
- In the developer portal, create a mapping like this: `/foo` -> `foo.com`
- Then in your code, when initializing the SDK, you will make a function call.

```javascript
import {patchUrlMappings} from '@discord/embedded-app-sdk';
const isProd = process.env.NODE_ENV === 'production'; // Actual dev/prod env check may vary for you

async function setupApp() {
  if (isProd) {
    patchUrlMappings([{prefix: '/foo', target: 'foo.com'}]);
  }
  // start app initialization after this....
}
```

Note: `patchUrlMappings` is modifying your browser's `fetch`, `WebSocket`, and `XMLHttpRequest.prototype.open` global variables. Depending on the library, you may see side effects from using this helper function. It should be used only when necessary.

---

---

Source: developers/activities/development-guides/local-development.mdx
Distance: 0.4542
[Local Development]
URL Mapping
Activities in Discord are "sandboxed" via a Discord proxy. This is done to hide the users' IP addresses, your application's IP addresses, and to block URLs from known malicious endpoints. As an application owner, you can configure the proxy to allow network requests to external endpoints.

Because your application is "sandboxed", it will be unable to make network requests to external URLs. Let's say you want request `https://some-api.com`. To enable reaching this url from inside your application, you will create a new url mapping, with the `PREFIX` set to
`/api` and `TARGET` set to `some-api.com`. Now you can make requests to `/api` from inside of your application, which will be forwarded, via Discord's proxy to `some-api.com`.

---

Source: developers/activities/building-an-activity.mdx
Distance: 0.4394
[Building Your First Activity in Discord]
Calling external resources from your activity
Before we call your backend activity server, we need to be aware of the Discord proxy and understand how to avoid any Content Security Policy (CSP) issues.

Learn more about this topic in the guides for Constructing a Full URL and Using External Resources.

---

Source: developers/activities/building-an-activity.mdx
Distance: 0.6493
[Building Your First Activity in Discord]
Set up your Activity URL Mapping
Because Activities are in a sandbox environment and go through the Discord proxy, you'll need to add a public URL mapping to serve your application and make external requests in your Activity. Since we're developing locally, we'll use the public endpoint we just set up.

Back in your app's settings, click on the **URL Mappings** page under **Activities** on the left-hand sidebar. Enter the URL you generated from `cloudflared` in the previous step.

Configuring your URL Mapping

| PREFIX | TARGET                                  |
|--------|-----------------------------------------|
| `/`    | `funky-jogging-bunny.trycloudflare.com` |

Read details about URL Mapping in the development guide.

Related image references (CLIP):
Image: images/tutorials/linked-roles-verify-endpoint.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3510
Image: images/tutorials/linked-roles-connected.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3507
````

**Final answer**

The Content Security Policy (CSP) block occurs because Discord's sandbox environment restricts direct network requests to external domains. Your embedded web app cannot make direct HTTP requests to your backend API due to this restriction.

### Why This Happens:
Discord's proxy sandbox blocks external URLs to protect users and prevent malicious activity. Any attempt to fetch data from an external API (e.g., `https://your-backend.com`) will be blocked with a `blocked:csp` error because the request is not allowed by the sandbox.

### How to Fix It:
Use **URL Mappings** in the Discord Developer Portal to allow your app to make requests to your backend API via a safe, mapped endpoint.

#### Steps:
1. **Go to your app's settings** in the Discord Developer Portal.
2. Navigate to the **URL Mappings** section under **Activities**.
3. Add a mapping with:
   - **PREFIX**: `/api` (or any path you prefer)
   - **TARGET**: `https://your-backend-api.com` (your actual backend API URL)
4. Save the mapping.

Now, in your embedded web app, you can make requests to `/api` (e.g., `fetch('/api/data')`), which will be forwarded through Discord's proxy to your backend API.

> ✅ This allows your app to securely access external data without violating CSP.

#### Optional: Use `patchUrlMappings` (Advanced)
If your app uses third-party libraries that make direct requests to external domains, you can use the `patchUrlMappings` API to override the default behavior:

```javascript
import { patchUrlMappings } from '@discord/embedded-app-sdk';

async function setupApp() {
  patchUrlMappings([{ prefix: '/api', target: 'https://your-backend-api.com' }]);
  // Initialize your app after this
}
```

> ⚠️ Note: `patchUrlMappings` modifies global network functions (fetch, XMLHttpRequest). Use it only when necessary and be aware of potential side effects.

---

### Summary:
- Discord blocks direct external requests due to CSP and sandboxing.
- Fix by configuring a URL mapping in the Developer Portal.
- Use `patchUrlMappings` only if third-party libraries require direct access.

**Source Files**:
- `developers/activities/development-guides/networking.mdx`
- `developers/activities/development-guides/local-development.mdx`
- `developers/activities/building-an-activity.mdx`

### Test 2: What is the Gateway Close Event code for Invalid Shard, and can you reconnect?

Thread: `docs-2`  
Tool selection: PASS

Expected: search_discord_docs

**Tool calls**

- `search_discord_docs` — `{"query": "What is the Gateway Close Event code for Invalid Shard, and can you reconnect?"}`

**Tool results**

`search_discord_docs`

````text
Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.3604
[Opcodes and Status Codes]
Gateway Close Event Codes
In order to prevent broken reconnect loops, you should consider some close codes as a signal to stop reconnecting. This can be because your token expired, or your identification is invalid. This table explains what the application defined close codes for the gateway are, and which close codes you should not attempt to reconnect.

| Code | Description           | Explanation                                                                                                                                                                                                                                  | Reconnect |
|------|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| 4000 | Unknown error         | We're not sure what went wrong. Try reconnecting?                                                                                                                                                                                            | true      |
| 4001 | Unknown opcode        | You sent an invalid Gateway opcode or an invalid payload for an opcode. Don't do that!                                                                                | true      |
| 4002 | Decode error          | You sent an invalid payload to Discord. Don't do that!                                                                                                                                          | true      |
| 4003 | Not authenticated     | You sent us a payload prior to identifying, or this session has been invalidated.                                                                                                                  | true      |
| 4004 | Authentication failed | The account token sent with your identify payload is incorrect.                                                                                                                                | false     |
| 4005 | Already authenticated | You sent more than one identify payload. Don't do that!                                                                                                                                                                                      | true      |
| 4007 | Invalid `seq`         | The sequence sent when resuming the session was invalid. Reconnect and start a new session.                                                                                                      | true      |
| 4008 | Rate limited          | Woah nelly! You're sending payloads to us too quickly. Slow it down! You will be disconnected on receiving this.                                                                                                                             | true      |
| 4009 | Session timed out     | Your session timed out. Reconnect and start a new one.                                                                                                                                                                                       | true      |
| 4010 | Invalid shard         | You sent us an invalid shard when identifying.                                                                                                                                                        | false     |
| 4011 | Sharding required     | The session would have handled too many guilds - you are required to shard your connection in order to connect.                                                                                       | false     |
| 4012 | Invalid API version   | You sent an invalid version for the gateway.                                                                                                                                                                                                 | false     |
| 4013 | Invalid intent(s)     | You sent an invalid intent for a Gateway Intent. You may have incorrectly calculated the bitwise value.                                                                                        | false     |
| 4014 | Disallowed intent(s)  | You sent a disallowed intent for a Gateway Intent. You may have tried to specify an intent that you have not enabled or are not approved for. | false     |

---

Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.5763
[Opcodes and Status Codes]
Gateway
All gateway events in Discord are tagged with an opcode that denotes the payload type. Your connection to our gateway may also sometimes close. When it does, you will receive a close code that tells you what happened.

---

Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.6093
[Opcodes and Status Codes]
Voice Close Event Codes
| 4014 | Disconnected                  | Disconnect individual client (you were kicked, the main gateway session was dropped, etc.). Should not reconnect.                                                                                                                                                                                                |
| 4015 | Voice server crashed          | The server crashed. Our bad! Try resuming.                                                                                                                                                                                                     |
| 4016 | Unknown encryption mode       | We didn't recognize your encryption.                                                                                                                                                                                              |
| 4017 | E2EE/DAVE protocol required   | This channel requires a client supporting E2EE via the DAVE Protocol                                                                                                                                                                 |
| 4020 | Bad request                   | You sent a malformed request                                                                                                                                                                                                                                                                                     |

---

Source: developers/topics/opcodes-and-status-codes.mdx
Distance: 0.6517
[Opcodes and Status Codes]
RPC Close Event Codes
| Code | Name              | Description                                                               |
|------|-------------------|---------------------------------------------------------------------------|
| 4000 | Invalid client ID | You connected to the RPC server with an invalid client ID.                |
| 4001 | Invalid origin    | You connected to the RPC server with an invalid origin.                   |
| 4002 | Rate limited      | You are being rate limited.                                               |
| 4003 | Token revoked     | The OAuth2 token associated with a connection was revoked, get a new one! |
| 4004 | Invalid version   | The RPC Server version specified in the connection string was not valid.  |
| 4005 | Invalid encoding  | The encoding specified in the connection string was not valid.            |

Related image references (CLIP):
Image: images/activities/enable-activities.png | Source: developers/activities/building-an-activity.mdx | Similarity: 0.2853
Image: images/tutorials/linked-roles-verify-endpoint.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.2832
````

**Final answer**

The Gateway Close Event code for **Invalid Shard** is **4010**.

According to the table in the documentation:
- **Code 4010 (Invalid shard)**: You sent us an invalid shard when identifying.
- **Reconnect**: **false**

This means that when you receive a close code of 4010, you should **not attempt to reconnect**. The issue is with the shard configuration, and the connection must be corrected before attempting to reconnect.

### Test 3: What's today's date?

Thread: `time-1`  
Tool selection: PASS

Expected: get_time

**Tool calls**

- `get_time` — `{"timezone": "Africa/Cairo"}`

**Tool results**

`get_time`

````text
Thursday 10 December 2026, 16:52:11 EET (+0200)
````

**Final answer**

Thursday 10 December 2026, 16:52:11 EET (+0200)

### Test 4: What are Linked Roles in Discord?

Thread: `linked-roles`  
Tool selection: PASS

Expected: search_discord_docs

**Tool calls**

- `search_discord_docs` — `{"query": "What are Linked Roles in Discord?"}`

**Tool results**

`search_discord_docs`

````text
Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.3499
[Configuring App Metadata for Linked Roles]
Introduction
Linked roles are a type of role in Discord that requires a user to connect to 3rd-party services and meet defined criteria. A role's criteria could just include the user connecting to that service, but it's often more narrow—like having a verified account, having certain stats, or having more than a certain number of followers.

Apps can define their own role connection metadata, which admins can use to configure linked roles in servers where that app is installed. Apps must also set up an OAuth2 flow to allow users to authenticate and grant the required `role_connections.write` scope.

This tutorial walks through building a Discord app in JavaScript with linked roles support.

All of the sample code used in this tutorial can be found in the `linked-roles-sample` GitHub repo

---

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.4344
[Configuring App Metadata for Linked Roles]
Acquiring the role
To acquire your newly created role, click the server name in the upper left corner of the screen, and select `Linked Roles`. Click on your role, and it will present the opportunity to connect your account.

When you connect your account, one of the scopes requested in the OAuth flow is `role_connections.write`, which is required for an app to update a user's role connection information.

Connect accounts

Click on the linked role criteria. This should lead to the Discord OAuth2 consent screen. Click `Authorize`, and then return to Discord. 

Consent Dialog

After returning to Discord, you should see your account granted the linked role.

Connected

Finally, create a new private channel, and add the new linked role.

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.5227
[Configuring App Metadata for Linked Roles]
Creating the linked role
To try out the app, we'll create a linked role in a server where you have admin permissions. Open up the **Server Settings**, select **Roles**, and click on `Create Role`.

Give the role a name, save it, then click on `Links`. Click the `Add requirement` button, and you should see your bot in the list of available Apps. Click on it, and you will see a setup screen where you can configure specific criteria for your role.

Verification Setup

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.5647
[Configuring App Metadata for Linked Roles]
Registering your metadata schema
As a one-time step, you must tell Discord which metadata fields you are going to allow admins to use for linked roles associated with your app.

To configure connection metadata for your app, you'll call the PUT /users/@me/applications/&lt;application_id&gt;/role-connection method with application connection role metadata. In the sample app, this is handled in `src/register.js`, and can be run via the command line.

Go back to Glitch, click the **terminal** tab, and run the following command:

```
$ node src/register.js
```

Register Metadata Schema

Related image references (CLIP):
Image: images/tutorials/linked-roles-connect-account.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3503
Image: images/tutorials/linked-roles-consent-dialog.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3447
````

**Final answer**

Linked roles in Discord are a type of role that requires users to connect to third-party services and meet specific criteria set by an app. These criteria can include having a verified account, achieving certain stats, or having a minimum number of followers.

To create a linked role, admins in a server must:

1. Go to **Server Settings > Roles > Create Role**.
2. Name the role and save it.
3. Click on **Links** and then **Add requirement**.
4. Select the app from the list of available apps and configure specific criteria for the role.

Apps must define their own role connection metadata and implement an OAuth2 flow that includes the `role_connections.write` scope to allow users to authenticate and grant permission to update role connection information.

Users can connect to a linked role by:
- Clicking on the role in the server settings.
- Authorizing via the Discord OAuth2 consent screen.
- After authorization, the user's account is granted the linked role.

The app must register its metadata schema via a PUT request to `/users/@me/applications/<application_id>/role-connection` to define which metadata fields admins can use for linked roles.

Source file paths:
- developers/tutorials/configuring-app-metadata-for-linked-roles.mdx

### Test 5: Give me the .env variables needed for that tutorial, with a comment header containing today's date.

Thread: `linked-roles`  
Tool selection: PASS

Expected: search_discord_docs, get_time

**Tool calls**

- `search_discord_docs` — `{"query": "What are Linked Roles in Discord?\nGive me the .env variables needed for that tutorial, with a comment header containing today's date."}`
- `get_time` — `{"timezone": "Africa/Cairo"}`

**Tool results**

`search_discord_docs`

````text
Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.4074
[Configuring App Metadata for Linked Roles]
Configure your app
There's already some code in your `server.js` file, but you’ll need your app’s token and ID to make requests. All of your credentials can be stored directly in the `.env` file.

It bears repeating that you should never check any credentials or secrets into source control. The getting started project's `.gitignore` comes pre-loaded with `.env` to prevent it.

First, copy your bot user’s token from earlier and paste it in the `DISCORD_TOKEN` variable in your `.env` file.

Next, navigate to your app settings in the developer portal, and navigate to OAuth2 -> General. Copy the Client ID and Client Secret for your application, and paste the values as `DISCORD_CLIENT_ID` and `DISCORD_CLIENT_SECRET` in your `.env`. 

Configure OAuth2

Now, we need to set the Redirect URL that will be used for our OAuth2 flow. Go back to Glitch, and click the `Share` button for your project. Copy the public live URL for your app:

Glitch Share

Go back to the OAuth2 -> General tab in the Discord developer portal, and add a new redirect for your app using the Glitch URL and the `/discord-oauth-callback` route. Copy this URL, then paste it as `DISCORD_REDIRECT_URI` in your `.env`. 

Go to the General Information tab in the developer portal, and scroll down to the `Linked Roles Verification Url` field. Paste the base URL to your Glitch app, add the `/linked-role` route, then save.

For the Glitch project used in the screenshots, the verification URL would be `https://adjoining-crawling-yamamomo.glitch.me/linked-role`

Verify endpoint

Finally, to generate a unique cookie secret, go back to Glitch, and click on the `Terminal` tab. Run the following commands:

```
$ node
crypto.randomUUID()
```

Copy the randomly generated UUID, and paste it into your `.env` as `COOKIE_SECRET`. Your `.env` should look something like this:

```
DISCORD_CLIENT_ID: <your OAuth2 client Id>
DISCORD_CLIENT_SECRET: <your OAuth2 client secret>
DISCORD_TOKEN: <your bot token>
DISCORD_REDIRECT_URI: https://<your-project-name>.glitch.me/discord-oauth-callback
COOKIE_SECRET: <random generated UUID>
```

---

Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx
Distance: 0.5851
[Configuring App Metadata for Linked Roles]
Project structure
All of the files for the project are on the left-hand side. Here's a quick glimpse at the structure:

```
├── assets     -> images used in this tutorial
├── src
├──├── config.js  -> Parsing of local configuration
├──├── discord.js -> Discord specific auth & API wrapper
├──├── register.js -> Tool to register the metadata schema
├──├── server.js  -> Main entry point for the application
├──├── storage.js -> Provider for storing OAuth2 tokens
├── .env -> your credentials and IDs
├── .gitignore
├── package.json
└── README.md
```

---

Source: developers/tutorials/developing-a-user-installable-app.mdx
Distance: 0.6184
[Developing A User-Installable App]
Fetching app credentials
While we're in your app's settings, we'll want to get a few sensitive values for your app, like its token and ID.

Your token is used to authorize API requests and carry your app's permissions, so they are *highly* sensitive. Make sure to never share your token or check it into any kind of version control.

Back in your project folder, rename the `.env.sample` file to `.env`. `.env` is where we'll store all of your app's credentials.

We'll need three values from your app's settings for your `.env` file:

- On the **General Information** page, copy the value for **Application ID**. In `.env`, replace `` with the ID you copied.
- Back on the **General Information** page, copy the value for **Public Key**, which is used to ensure HTTP requests are coming from Discord. In `.env`, replace `` with the value you copied.
- On the **Bot** page under **Token**, click "Reset Token" to generate a new bot token. In `.env`, replace `` with your new token.

Now that you have the credentials you need, we'll configure your app to support different installation contexts.

---

Source: developers/activities/building-an-activity.mdx
Distance: 0.6226
[Building Your First Activity in Discord]
Fetch Your OAuth2 Credentials
To use information related to a user (like their username) or a server (like the server's avatar), your app must be granted specific OAuth **scopes**.

For our sample app, we'll be requesting three scopes: `identify` to access basic information about a user, `guilds` to access basic information about the servers a user is in, and `applications.commands` to install commands. We'll request these later on in the guide, but a full list of scopes you can request is in the OAuth2 documentation.

When requesting scopes later on, you'll need to pass your app's OAuth2 identifiers. For now, we'll copy these identifiers into your project's environment file.

In the root of your project, there is an `example.env` file. From the root of your project, run the following to copy it into a new `.env` file:

```
cp example.env .env
```

**Secure Your Secrets**

Your `DISCORD_CLIENT_SECRET` and `DISCORD_BOT_TOKEN` are *highly* sensitive secrets. Never share either secrets or check them into any kind of version control.

Back in your app's settings, click on **OAuth2**:
1. **Client ID**: Copy the value for Client ID and add it to your `.env` file as **`VITE_CLIENT_ID`**. This is the public ID that Discord associates with your app, and is almost always the same as your App ID.
2. **Client Secret**: Copy the value for Client Secret and add it to your `.env` as **`DISCORD_CLIENT_SECRET`**. This is a private, sensitive identifier that your app will use to grant an OAuth2 `access_token`, and should never be shared or checked into version control.

**Why is there a VITE_ prefix before our Client ID?**

Prefixing the `CLIENT_ID` environment variable with `VITE_` makes it accessible to our client-side code. This security measure ensures that only the variables you intend to be accessible in the browser are available, and all other environment variables remain private. You can read details in the Vite documentation.

 Step 2 Checkpoint 

By the end of Step 2, make sure you have:
- Set up a placeholder Redirect URI
- Added your app's Client ID and Client Secret to your project's `.env` file.

Related image references (CLIP):
Image: images/tutorials/linked-roles-connect-account.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3334
Image: images/tutorials/linked-roles-consent-dialog.png | Source: developers/tutorials/configuring-app-metadata-for-linked-roles.mdx | Similarity: 0.3167
````

`get_time`

````text
Thursday 10 December 2026, 16:52:27 EET (+0200)
````

**Final answer**

DISCORD_CLIENT_ID: <your OAuth2 client ID>
DISCORD_CLIENT_SECRET: <your OAuth2 client secret>
DISCORD_TOKEN: <your bot token>
DISCORD_REDIRECT_URI: https://<your-project-name>.glitch.me/discord-oauth-callback
COOKIE_SECRET: <randomly generated UUID>

# Thursday 10 December 2026

### Test 6: Hi, what can you help me with?

Thread: `greeting`  
Tool selection: PASS

Expected: No tool

**Tool calls**

No tools called.

**Tool results**

No tool results.

**Final answer**

I can help you with Discord-related topics such as:

- Discord API documentation and usage
- Setting up and configuring .env files for Discord bots
- Understanding URL mappings and network requests for Discord integrations
- Current Discord service status
- Time-related queries (e.g., current date and time)

Let me know what specific topic or issue you'd like assistance with!

### Test 7: Is Discord down right now?

Thread: `status`  
Tool selection: PASS

Expected: get_discord_status

**Tool calls**

- `get_discord_status` — `{}`

**Tool results**

`get_discord_status`

````text
Status: All Systems Operational
Indicator: none
Page last updated: 2026-12-10T06:14:55.578-08:00
Checked at: 2026-12-10T14:52:49.498952+00:00
Source: https://discordstatus.com/api/v2/status.json
````

**Final answer**

Discord is currently up and running. The status indicates "All Systems Operational." The last update was on December 10, 2026, at 06:14 AM PST.


## Bonus 1. Multimodal embeddings

CLIP (`sentence-transformers/clip-ViT-B-32`) encodes referenced local images. The separate FAISS `IndexFlatIP` stores normalized image embeddings, queried by CLIP text embeddings using cosine similarity. The documentation tool returns image references alongside the text context. The notebook also displays retrieved images.

Referenced local images: 45  
Indexed images: 45  
Unresolved or external references: 9  
Failed image decodes: 0

Example query: Discord developer portal activity URL mappings settings screenshot

```json
[
  {
    "image": "images/activities/supported-platforms.png",
    "sources": [
      "developers/activities/development-guides/mobile.mdx"
    ],
    "similarity": 0.36948662996292114
  },
  {
    "image": "images/activities/default_orientation_lock_state.png",
    "sources": [
      "developers/activities/development-guides/layout.mdx"
    ],
    "similarity": 0.3652021884918213
  },
  {
    "image": "images/activities/enable-activities.png",
    "sources": [
      "developers/activities/building-an-activity.mdx"
    ],
    "similarity": 0.3564903140068054
  }
]
```

## Bonus 2. FastAPI application

Run the FastAPI section of the notebook. The server exposes `/` (web chat), `/chat` (POST), `/health` (GET), and `/image/{image_id}` (GET). The app can be opened from the Colab port window while the runtime is active. The notebook tests the API using real HTTP requests.

```json
{
  "health": {
    "status": "ok",
    "text_vectors": 314,
    "image_vectors": 45
  },
  "chat": {
    "thread_id": "api-test",
    "answer": "Thursday 10 December 2026, 16:52:57 EET (+0200)",
    "tools": [
      {
        "name": "get_time",
        "args": {
          "timezone": "Africa/Cairo"
        },
        "id": "734ee67c-0cb8-4423-b7ff-d967b8918d34",
        "type": "tool_call"
      }
    ],
    "images": []
  }
}
```

## Bonus 3. Live Discord status

The `get_discord_status` tool makes a request to `https://discordstatus.com/api/v2/status.json`. The live response, tool arguments, and final answer are recorded in the last trace in section 7. No token is needed. An API failure is reported rather than inventing a status.

## Sources

Discord API Docs: https://github.com/discord/discord-api-docs (revision `6f72f0333fc723a1c2951a1c21df3d64532897de`). Documentation: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/); code samples: MIT. The retrieved documentation excerpts and adaptations retain that license. The retrieved excerpts are attributed to their original source paths.

## Submission

Save the executed `Discord_Activities_Agent_Full.ipynb` with its outputs and upload it together with this README, `agent_graph.png`, and the exported JSON files to GitHub. The notebook contains the application code and all setup steps. The API server is temporary and runs only while the Colab session is active.
