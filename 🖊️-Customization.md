# 🏠 Overview
This page provides a guide for customizing your MineSphere template. It is designed to help server owners or developers personalize their landing page to match their branding and server identity. 
> [!NOTE]
> If you still have questions or encounter any issues during installation, please reach out trough following support channels:
> - **[Support (Forums)](https://www.robiofficial.com/t/support)**

## 🖼️ Background
The background is set via CSS in the `<style>` section:
```ruby
body {
  background-image: url('https://wallpapercave.com/uwp/uwp4554911.jpeg');
  background-size: cover;
  ...
}
```
**Steps to change it:**  
- 1️⃣ Find the `background-image` property inside the `body` selector.  
- 2️⃣ Replace the URL with your own image URL.  
- 3️⃣ Save the file and refresh your page to see the new background.  
> [!TIP]
> You can also use local images (in the same folder as `index.html`). Like:
> ```ruby
> background-image: url('images/background.jpg');
> ```

## 🪦 Logo
The logo is inside the `.logo` div:
```ruby
<div class="logo">
  <img src="https://img.icons8.com/?size=100&id=16462&format=png&color=000000" alt="Minecraft Server Logo">
</div>
``` 
**Steps to change it:**   
- 1️⃣ Replace the `scr` URL with your own logo URL:
```ruby
<img src="https://yourwebsite.com/logo.png" alt="My Server Logo">
```
- 2️⃣ Adjust the `max-width` in the CSS if needed:
```ruby
.logo img {
  max-width: 300px;
}
```

## ⏯️ Buttons
Buttons are defined as `<a>` elements inside the `.buttons` div:
```ruby
<div class="buttons">
  <a href="https://discord.com" class="minecraft-button" target="_blank">Discord</a>
  <a href="https://tebex.io" class="minecraft-button" target="_blank">Store</a>
</div>
```
**Steps to customize:**
- 1️⃣ Change the URL in the `href` attribute:
```ruby
<a href="https://yourdiscordlink.com" class="minecraft-button" target="_blank">Discord</a>
```
- 2️⃣ Change the button text if needed:
```ruby
<a href="https://yourstore.com" class="minecraft-button" target="_blank">Buy Items</a>
```
- 3️⃣ Save and refresh the page.
> [!TIP]
> To change button colors or style, edit the `.minecraft-button` CSS rules in the `<style>` section.

## 🔢 IP Address
The IP display is inside the `.server-ip` div:
```ruby
<div class="server-ip" onclick="copyIP()">
  <span id="server-ip-text">play.yourserver.com</span>
  <img src="https://img.icons8.com/ios-glyphs/30/00ffcc/copy.png" alt="Copy Icon"/>
</div>
```
**Steps to update the IP:**
- 1️⃣ Replace the text inside `<span id=server-ip-text>`:
```ruby
<span id="server-ip-text">play.myserver.com</span>
```
- 2️⃣ Save the file.
- 3️⃣ Clicking on the IP will still copy the new IP to the clipboard automatically.