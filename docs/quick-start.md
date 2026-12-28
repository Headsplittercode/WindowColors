[Window Colors](../README.md) / Quick start

# Set up your first workspace

This walkthrough uses two windows of the same editor. One holds your game project and the other holds your website. You can try it with any two open windows.

## Get the app

Window Colors is currently in private testing. Once a public build is available, open [Releases](https://github.com/Headsplittercode/WindowColors/releases) and look under **Assets**.

| Package | How to start |
| --- | --- |
| Windows x64 installer (MSI) | Run the installer and open Window Colors from the Start menu. |
| Portable ZIP | Extract the entire archive to a folder. Keep the files together and run `WindowColors.exe` from the extracted folder. |

The automatically generated **Source code** archives contain this repository’s documentation. For the app, choose the MSI or the portable ZIP.

## Color two windows of the same app

1. Open both editor windows. In Window Colors, create two projects called **Game** and **Website**.
2. Select **Game** in the sidebar and choose cyan in the color inspector. Select **Website** and choose pink.
3. In **Open Windows**, drag the first editor window onto **Game** in the sidebar. Drag the second onto **Website**.
4. Select a project to adjust the border thickness for its windows. Select an individual window to change only that window.

Assigning a window to a project leaves it where it is on your desktop.

## Save the layout

1. Open **Combine Projects** and select the monitor you want to use.
2. Choose a side-by-side layout and drag one editor window into each zone. Swap them by dragging one card onto the other.
3. Check the preview, apply the layout and save the workspace.
4. Move one window, then restore the saved workspace to check that both windows return to their zones.

## Troubleshooting

| What you see | What to try |
| --- | --- |
| An app is missing from the list | Open its main window. An app running only in the system tray may have no window to assign. |
| The title bar stays the same color | Try a colored border. Some apps handle their own title bars. |
| A window keeps a different color | Check whether it has an individual color override. Select **Follow Project** if you want it to inherit the project color. |
| A window is missing from a restored layout | Reopen the window and assign it to the correct zone. |

If the problem continues, [report a bug](https://github.com/Headsplittercode/WindowColors/issues/new?template=bug_report.yml). Issues are public. Crop personal information out of screenshots and leave out private window titles, file paths and account details.
