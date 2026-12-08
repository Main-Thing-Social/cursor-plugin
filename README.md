# main thing in Cursor

Use Cursor to ask questions about your main thing workspace, including patterns, tests, and performance.

Before you can use this, you need a [main thing account](https://mainthing.social/).

## Set up

### 1. Get the plugin folder

1. Open the [main thing Cursor plugin repository](https://github.com/Main-Thing-Social/cursor-plugin).
2. Click the green **Code** button → **Download ZIP** (last option). Save this in a location you can access later like **Downloads** or **Desktop**.
3. Open Finder and go to where it was downloaded. Unzip the file (double click on it).
4. Remember where you saved the `cursor-plugin` folder.

If you use Git, you can clone the repository instead:

    git clone https://github.com/Main-Thing-Social/cursor-plugin.git

### 2. Add it to Cursor

1. Open **Cursor → Settings → Plugins**.
2. Select **Install local plugin**.
3. Choose the `cursor-plugin` folder you unzipped.

### 3. Restart Cursor

Fully quit Cursor and open it again. On a Mac, select **Cursor → Quit Cursor**.

### 4. Check the connection

In Cursor settings, open **MCP** (sometimes under **Features**). Look for **main thing** and check that theres a green circle and all 12 tools are enabled.

### 5. Connect your accounts

1. Open Chat in Cursor and type: `run get_access`.
2. Cursor will prompt you to open main thing in your browser. Allow this.
3. In your browser, select **Allow connection**.
4. Return to Cursor. If it still asks for access, run `get_access` again.

Cursor can now use your workspace data to answer questions.

## Try it

Ask Cursor in plain language:

- `tell me about my account` to see your account and workspace.
- `what's performing well?` to see what is working in your content.
Ask anything you want to know about your account and strategy going forward.

## If it will not connect

In Cursor’s MCP settings, add the server manually:

- **Name:** `main thing`
- **URL:** `https://mainthing-backend.onrender.com/mcp`

Restart Cursor, then repeat step 5 to connect your account.
