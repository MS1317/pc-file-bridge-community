# Setup guide: connect ChatGPT to your PC

By the end of this guide, ChatGPT will be able to open and edit files in a folder you choose on your Windows PC.

**Time:** about 20 minutes
**You need:**
- A Windows 10 or 11 PC
- A ChatGPT plan that includes developer mode for custom connectors
- A free [Tailscale](https://tailscale.com) account, which lets ChatGPT reach your PC securely

---

## Step 1: Install Git, Node.js and pnpm

Open **PowerShell** from the Start menu and run these three commands, one at a time:

```powershell
winget install Git.Git
winget install OpenJS.NodeJS.LTS
npm install -g pnpm@9
```

Close PowerShell and open it again, so it picks up the new programs.

**Check:** run `node -v`. You should see a version number such as `v22.12.0` or newer.

---

## Step 2: Download PC File Bridge

Pick where you want it to live, for example your Desktop, then run:

```powershell
cd $HOME\Desktop
git clone https://github.com/MS1317/pc-file-bridge-community.git
cd pc-file-bridge-community
pnpm install
```

---

## Step 3: Start the bridge

```powershell
pnpm bridge:start
```

The first start takes a minute. It also creates a `data` folder with your private tokens.

> **Keep this window open.** The bridge stops when you close it. To start it automatically when you log in, see [Start at sign-in](../README.md#start-at-sign-in).

---

## Step 4: Choose the folder ChatGPT can use

1. In your browser, open **http://127.0.0.1:4778**.
2. Sign in by pasting the text inside `data\auth-token.txt`. You can open it with Notepad.
3. Go to **Workspaces** and add a folder. Start with an empty test folder, not your real projects.

---

## Step 5: Allow edits (optional)

ChatGPT can only read files until you allow edits.

1. Go to **Access Control**.
2. Paste the text inside `data\local-admin-token.txt`.
3. Turn on **Allow file and spreadsheet modifications**.

Leave **terminal commands** off unless you really need them.

**Check:** open a second PowerShell window in the same folder and run `pnpm preflight:mcp`. Every line should say `PASS`.

---

## Step 6: Put the bridge online with Tailscale

ChatGPT runs on the internet, so it needs a secure address to reach your PC.

1. Install Tailscale from [tailscale.com/download](https://tailscale.com/download) and sign in.
2. In the second PowerShell window, run:

   ```powershell
   pnpm tunnel:tailscale
   ```

3. If Tailscale says Funnel isn't enabled, open the link it prints, turn Funnel on, and run the command again.

**Check:** Tailscale prints an address like `https://your-pc.your-tailnet.ts.net`. Note it down.

> **Use the address without a port number.** If you see `:8443` or `:10000` in the address, ChatGPT may not connect. See [If something goes wrong](#if-something-goes-wrong).

---

## Step 7: Build your ChatGPT address

Get your connector token:

```powershell
pnpm token:mcp
```

Your ChatGPT address is the Tailscale address, then `/mcp/`, then the token:

```
https://your-pc.your-tailnet.ts.net/mcp/YOUR_TOKEN
```

> **Treat this address like a password.** Anyone who has it can use your bridge.

---

## Step 8: Add the connector in ChatGPT

1. In ChatGPT, open **Settings** and turn on **developer mode**. It's usually under the connectors or apps settings; menu names change from time to time.
2. Create a new custom connector:
   - **Name:** PC File Bridge
   - **Server URL:** the address from Step 7
   - **Authentication:** No authentication
3. Tick **I understand and want to continue**, then click **Create**. The button may say **Create as a plugin**.

---

## Step 9: Try it

Start a new chat, turn on the PC File Bridge connector, and ask:

> List my workspaces, then create a file called hello.txt that says "Hello from ChatGPT".

Open your folder. `hello.txt` should be there.

---

## If something goes wrong

| What you see | What to do |
|---|---|
| ChatGPT: "Couldn't reach the MCP server" | Check the bridge window from Step 3 is still open. Run `pnpm tunnel:tailscale:status` and make sure your address has no port number. If it's missing, run `pnpm tunnel:tailscale` again. The error also mentions "tunnel-client"; you don't need that. |
| The dashboard says the token was rejected | Paste `data\auth-token.txt`, not one of the other token files. |
| ChatGPT says file edits are disabled | Turn on edits in Step 5. |
| `pnpm` is not recognised | Close and reopen PowerShell, or run `npm install -g pnpm@9` again. |
| "Port is already in use" | Another copy is running. Run `pnpm bridge:stop`, then `pnpm bridge:start`. |

More fixes are in the [README troubleshooting table](../README.md#troubleshooting).

---

## Turn it off

- Stop sharing online: `pnpm tunnel:tailscale:off`. Run `pnpm tunnel:tailscale` again when you want ChatGPT back.
- Stop the bridge: close its window, or run `pnpm bridge:stop`.
- Lock out old connectors: `pnpm token:mcp:rotate`, then update the address in ChatGPT.
