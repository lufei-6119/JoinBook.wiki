# 📥 Installation

This page explains how to install **JoinBook** on your Minecraft server.

---

## 📋 Requirements

Before installing JoinBook, make sure you have:

* Minecraft Java Edition
* A supported Minecraft version
* A compatible server software such as Paper
* Access to the server's `plugins` directory

---

## 📦 Step 1 — Download JoinBook

Download the JoinBook `.jar` file from the project's official download page.

Make sure the version you download is compatible with your Minecraft server version.

---

## 📂 Step 2 — Install the Plugin

Locate your Minecraft server directory.

Find the:

```text
plugins/
```

directory.

Place the JoinBook `.jar` file inside it.

Your server directory should look similar to:

```text
server/
├── plugins/
│   ├── JoinBook.jar
│   └── ...
├── server.jar
└── ...
```

---

## ▶️ Step 3 — Start the Server

Start your Minecraft server.

If JoinBook has been installed correctly, it should be loaded automatically.

You can verify this by using:

```text
/plugins
```

and checking whether JoinBook appears in the plugin list.

---

## ⚙️ Step 4 — Configure JoinBook

After the first startup, JoinBook will generate its configuration files.

The main configuration file is:

```text
plugins/JoinBook/config.yml
```

Open the file with a text editor and customize it according to your needs.

---

## 🔄 Step 5 — Restart the Server

After modifying the configuration, restart your Minecraft server.

This ensures that all configuration changes are loaded correctly.

---

## 🎉 Installation Complete

JoinBook is now installed.

When a player joins your server for the first time, JoinBook will automatically provide the configured guide book.

---

## ❗ Troubleshooting

If JoinBook does not work, check the following.

### JoinBook does not appear in `/plugins`

Make sure:

* The `.jar` file is inside the correct `plugins` directory.
* The file is not corrupted.
* You are using a compatible server version.
* The server console does not show a loading error.

### JoinBook is disabled

Check the server console for errors related to:

```text
JoinBook
```

Configuration errors are one possible cause.

### The guide book is not given

Check:

1. JoinBook is enabled.
2. The player is joining for the first time.
3. Your configuration is valid.
4. There are no errors in the server console.

---

## 🧩 Optional Dependencies

JoinBook's core functionality does not require EssentialsX.

However, the **[Starter Kit](https://chatgpt.com/c/Starter-Kit)** feature requires the **EssentialsX plugin suite**.

See [Starter Kit](Starter-Kit) for more information.