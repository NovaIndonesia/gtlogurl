# gtlogurl

**LoginURL Dashboard Solution for Growtopia Private Servers.**

`gtlogurl` is a robust, easy-to-use, and highly customizable login system designed specifically for Growtopia Private Servers (GTPS). Built with performance and aesthetics in mind, it provides a seamless authentication experience for your players.

## Features

*   **Easy Integration:** Get your login server up and running in seconds.
*   **Customizable:** Easily change the server name and port to fit your needs.
*   **Secure:** Built-in Rate Limiting to prevent spam and abuse.
*   **Fast:** Uses compression for optimized data transfer.
*   **Responsive UI:** Comes with a pre-configured, good-looking login dashboard.
*   **Standard Compliant:** Fully compatible with standard Growtopia client login protocols.

## Installation

Install the package via npm:

```bash
npm install gtlogurl
```

## Usage

Using `gtlogurl` is incredibly simple. Require the package and initialize it with your desired configuration:

```javascript
require('gtlogurl')({
    port: 5000,          
    serverName: 'Growtopia'
});
```

That's it! Your login server is now running.

## API Endpoints & Routes

`gtlogurl` automatically handles the following routes required by the Growtopia client:

| Route | Method | Description |
| :--- | :--- | :--- |
| `/` | `GET` | **Health Check.** Returns a welcome message confirming the server name. |
| `/player/login/dashboard` | `ALL` | **Login Page.** Renders the graphical login dashboard (`dashboard.ejs`) where users can enter their credentials. Parses client data automatically. |
| `/player/growid/login/validate` | `ALL` | **Authentication.** Validates the user's GrowID and Password. Generates a session token upon success. |
| `/player/growid/checktoken` | `ALL` | **Token Verification.** Checks if a provided refresh token is valid. Redirects to the dashboard if invalid. |

##  Configuration Options

When initializing `gtlogurl`, you can pass an object with the following properties:

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `port` | `number` | `5000` | The network port the server will listen on. |
| `serverName` | `string` | `'Growland'` | The name of your server, displayed on the dashboard and welcome page. |

##  Credits & Authors

This project is proudly brought to you by:

*   **Created by:** [NovaIndonesia](https://github.com/NovaIndonesia)
*   **Credits:** YoruAkio

---
