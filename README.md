<div align="center">

# Unstruction

[![WordPress Theme Version](https://img.shields.io/wordpress/theme/v/unstruction?logo=wordpress&labelColor=%2321759B)](https://wordpress.org/themes/unstruction/)
[![WordPress Theme Downloads](https://img.shields.io/wordpress/theme/dt/unstruction?logo=wordpress&labelColor=%2321759B&color=green)](https://wordpress.org/themes/unstruction/)
[![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/DigitalMalayaliStudio/unstruction-wordpress-theme/total?logo=github&labelColor=%23181717&color=%232f81f7)](https://github.com/DigitalMalayaliStudio/unstruction-wordpress-theme/releases)

[![Static Badge](https://img.shields.io/badge/html-template-blue?logo=html5&logoColor=white&labelColor=E34F26)](https://github.com/DigitalMalayaliStudio/unstruction)
[![Static Badge](https://img.shields.io/badge/jekyll-theme-white?logo=jekyll&logoColor=white&labelColor=CC0000&color=grey)](https://github.com/DigitalMalayaliStudio/unstruction-jekyll-theme/)

A minimal, easy-to-setup free WordPress block theme to create a 'website under construction' or 'website under maintenance' page.

![Screenshot](screenshot.png)

[**Live Demo**](https://unstruction.digitalmalayali.in/) | [**Try Online**](https://playground.wordpress.net/?theme=unstruction)

</div>

## Contents
- [Unstruction](#unstruction)
  - [Contents](#contents)
  - [Features](#features)
  - [Installation](#installation)
  - [FAQ](#faq)
    - [How to set the date for the countdown timer?](#how-to-set-the-date-for-the-countdown-timer)
    - [How to change the contact details?](#how-to-change-the-contact-details)
    - [How to change the theme colour?](#how-to-change-the-theme-colour)
  - [Contributing](#contributing)
  - [License](#license)

## Features
- 😊 Based on the [Unstruction](https://github.com/DigitalMalayaliStudio/unstruction) template.
- 👞 Powered by [Shoelace](https://shoelace.style/), an amazing web components library.
- ⏱️ Displays a countdown timer until the website launch date.
- 🌙 Automatically chooses dark/light mode based on user's system preference.
- ☎️ Option to show the necessary contact info.

## Installation
You can either install Unstruction through [WordPress theme directory](https://wordpress.org/themes/unstruction/) or by downloading the latest version manually from the [Releases](https://github.com/DigitalMalayaliStudio/unstruction-wordpress-theme/releases).

## FAQ
### How to set the date for the countdown timer?

Go to **Tools** > **Theme File Editor**. In the Theme Files side panel, navigate to **assets** > **js** > **script.js**. On [line 14](https://github.com/DigitalMalayaliStudio/unstruction-wordpress-theme/blob/3799962532aad490d7c5eafacc1a2ad1e470533f/assets/js/script.js#L14), you can set the target date.

### How to change the contact details?

Open the Block Editor and expand the group block 'card' to find the 'contact' group. Edit the Custom HTML block to update your contact details.

### How to change the theme colour?

You can use Shoelace colour tokens to set a consistent theme across the website. By default, the colour token used is 'orange'. Go to **Tools** > **Theme File Editor** > **theme.json**. On [line 30](https://github.com/DigitalMalayaliStudio/unstruction-wordpress-theme/blob/3799962532aad490d7c5eafacc1a2ad1e470533f/theme.json#L30), change 'orange' to the colour token you prefer. Refer to [this](https://shoelace.style/tokens/color) guide for a list of available colour tokens.


## Contributing
[Bug reports](https://github.com/DigitalMalayaliStudio/unstruction-wordpress-theme) and [pull requests](https://github.com/DigitalMalayaliStudio/unstruction-wordpress-theme/pulls) are welcome. If you like this theme, please give it a star! And if you've used this theme on your website, feel free to add it below.

## License
The theme is available as open source under the terms of the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html).
