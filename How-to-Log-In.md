Logging in is a quick process, but may require you to open your browser's debug console. This page shows how logging in works for a few major browsers. Most other browsers should work basically the same.

(The images on this page can be expanded by clicking on them.)

## Start in the Terminal

Start the process in the terminal by running the command line tool. Then, open the URL in your browser of choice.

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/01%20get%20link.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/01%20get%20link.jpg" alt="Terminal window with Logitech login URL highlighted" width="600">
</a>

## Go to Your Browser

### Safari

Safari appears to no longer work for this process. Please use one of the other browsers listed here.

<details>
  <summary>View the instructions anyway</summary>

  Log in like normal.

  <a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/02%20safari%20log%20in.jpg">
    <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/02%20safari%20log%20in.jpg" alt="Logging into Logitech in Safari" width="600">
  </a>
  <br><br>

  Once you're finished logging in, Safari will display an error. This is expected, and totally OK! Copy the entire URL from the address bar, and proceed to [the last step](#Return-to-the-Terminal).

  <a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/03%20safari%20get%20code.jpg">
    <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/03%20safari%20get%20code.jpg" alt="Safari address bar with redirect URL pointed out" width="600">
  </a>
</details>

### Firefox

Log in like normal.

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/02%20firefox%20log%20in.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/02%20firefox%20log%20in.jpg" alt="Logging into Logitech in Firefox" width="600">
</a>
<br><br>

You will be directed to a page that says it's launching an app, but nothing will happen after that. Instead, right click in a blank space on the page, and click "Inspect" to open developer tools.

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/03%20firefox%20inspect.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/03%20firefox%20inspect.jpg" alt="Opening developer tools in Firefox" width="600">
</a>
<br><br>

Choose the Console tab in the developer tools. In the console, there should be a warning message saying that navigation was prevented to a URL. Copy the entire URL and proceed to [the last step](#Return-to-the-Terminal).

If the URL is not in the Console, try pressing the "Launch Application" button on the webpage and watch the console for a new message.

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/04%20firefox%20console.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/04%20firefox%20console.jpg" alt="Redirect URL shown in Firefox developer console" width="600">
</a>

### Chromium (Vivaldi, Brave, Edge, Chrome, etc.)

Log in like normal.

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/02%20vivaldi%20log%20in.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/02%20vivaldi%20log%20in.jpg" alt="Logging into Logitech in Chromium" width="600">
</a>
<br><br>

You will be directed to a page that says it's launching an app, but nothing will happen after that. Instead, right click in a blank space on the page, and click "Inspect" or "Inspect Element" to open developer tools. The option may be under a submenu (for example, Vivaldi has it under the Developer Tools menu).

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/03%20vivaldi%20inspect.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/03%20vivaldi%20inspect.jpg" alt="Opening developer tools in Chromium" width="600">
</a>
<br><br>

Choose the Console tab in the developer tools. In the console, there should be an error message saying that a URL failed to launch because it has no registered handler. Copy the entire URL and proceed to [the last step](#Return-to-the-Terminal).

If the URL is not in the Console, try pressing the "Launch Application" button on the webpage and watch the console for a new message.

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/04%20vivaldi%20console.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/04%20vivaldi%20console.jpg" alt="Redirect URL shown in Chromium developer console" width="600">
</a>

## Return to the Terminal

Paste the URL you copied from your browser into the input on the command line tool and press Return.

<a href="https://github.com/klanchman/homebridge-logi-circle-controls/raw/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/99%20enter%20code.jpg">
  <img src="https://github.com/klanchman/homebridge-logi-circle-controls/blob/320ac6ed860778a3403d3dc662a6514126de1e64/docs/images/wiki/login/99%20enter%20code.jpg" alt="Terminal window with redirect URL filled in" width="600">
</a>
<br><br>

At this point, you should be logged in!