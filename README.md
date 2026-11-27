# Vertical Split View Tabs for Zen Browser

Display split view tabs in a vertical layout in the sidebar for [Zen Browser](https://zen-browser.app/).

## Preview

|               Before               |               After               |
| :--------------------------------: | :-------------------------------: |
| ![Before](./assets/comparison.png) | ![After](./assets/screenshot.png) |

## Setup

The styles are in [`userChrome.css`](./userChrome.css). If you are already familiar with custom styles, paste the contents into your existing `userChrome.css` file.

Follow these steps if this is your first time:

### 1. Enable `userChrome.css`

- Navigate to `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.

### 2. Create or Modify `userChrome.css`

- Navigate to `about:profiles` and click `Open Directory` next to `Root Directory` of the profile you want to use. This is usually the default profile and the one that is currently active. The active profile will have a "This is the profile in use and it cannot be deleted." message above it.

- Then, navigate inside of or create a directory called `chrome` in this folder. Create or open a file called `userChrome.css` in this directory and paste the contents of [`userChrome.css`](./userChrome.css) into it.

### 3. Restart the Browser

- You may have to restart the browser for your changes to take effect.

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.
