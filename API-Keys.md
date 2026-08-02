To download games, itch-dl uses a mix of webpage scraping and calling official itch APIs. Served web pages behave a little different when you're logged in (more details in infoboxes, less restrictions), and a valid API key is required to authenticate requests to the API to fetch available files, etc. **Each key is roughly equivalent to full access to a single Itch account - do not share them with other people!**


## API Keys (Required)

- You can create or look up existing API keys [on itch.io](https://itch.io/user/settings/api-keys).
- Only `web` keys can be used by itch-dl - do not use existing `desktop` or `wharf` keys.
- You can save your key as `api_key` in the [configuration file](https://github.com/DragoonAethis/itch-dl/wiki/Configuration-Files) for easy access.
- You can also provide it with the `--api-key` argument to `itch-dl`.


## Cookies (Optional)

Note: Game sites downloaded with a cookie may contain the logged in user's details. Downloader tries to remove some of this info in page postprocessing, but it's not guaranteed to be 100% clear.

- Open a new private browser window and log into itch.io.
- Open your web browser devtools (F12) and go to Storage -> Cookies. (Screenshots below.)
- Copy the `itchio` cookie (NOT `itchio_token`, just `itchio`) and pass that as the `--cookie` argument.
- You can save your cookie as `cookie` in the [configuration file](https://github.com/DragoonAethis/itch-dl/wiki/Configuration-Files) for easy access.

## Grabbing cookies from browsers (F12/Devtools)

In all browsers, open dev tools with F12, Ctrl-Shift-I or Menu -> more Tools -> Web Developer Tools.

In Firefox:

<img width="1177" height="230" alt="image" src="https://github.com/user-attachments/assets/b6f2be70-f720-4e25-bced-cc041e05a010" />

In Chrome, Chromium, Edge, Brave, Opera, Vivaldi and Helium (UI might look a little different):

<img width="909" height="297" alt="image" src="https://github.com/user-attachments/assets/bb7b4fa2-7326-4c18-ae52-e8052cd2ac37" />

