# VS Code One Dark Pro Darker

Applies the **One Dark Pro Darker** palette from the local VS Code installation to the DSH interface.

The plugin is a Client module that registers theme-token overrides through the DSH theme service. It takes effect as soon as it is enabled and updates live, without restarting. It is a palette-only theme: the Dark appearance preference and the matching VS Code fonts/sizes live in the profile's `ui-theme` settings.

## Use

- Keep this bundle enabled in **Plugins**.
- Set **Settings → General → Appearance** to **Dark**.
- Disable the plugin to return to the built-in DSH palette.

## Scope

- No network requests, no host-side work, no files edited at runtime.
- Tokens mirrored from One Dark Pro Darker (v3.20.7): surfaces, text, borders, buttons, state colours, diffs, scrollbars, JSON tree colours and Shiki syntax colours.

## Use on another computer / 在其他电脑上使用

The bundle is self-contained. The palette is inlined in `client.js`; it does not
read this machine's VS Code installation or call the network.

1. Copy this whole directory (or the packed `.tgz`/`.zip`) to the other computer
   and keep it in a permanent location. The local install links to this
   directory, so do not delete or move it afterwards.
2. Install it as a local bundle in **Plugins → Add plugin** and enable
   `VS Code One Dark Pro Darker`. From the DSH CLI, add the directory with the
   same local-plugin command you use for local folders.
3. Set **Settings → General → Appearance** to **Dark**. The palette itself is
   supplied by the bundle; the appearance preference is separate.
4. Fonts and sizes are not part of the bundle. To reproduce this machine's
   match, set body/code/terminal size to `14` and the code and terminal font to
   `Consolas, Courier New, monospace` in the same settings page (or copy the
   `ui-theme` entry from the profile's `cordis.patch.yml`).

The manifest requires DSH `^0.3.0-rc.4`. A different DSH version may need the
`engines.dsh` range in `package.json` changed before installing.

此 bundle 是自包含的：配色已内联在 `client.js` 中，不读取本机的 VS Code 安装，
也不会联网。把整个目录（或打包后的 `.tgz`/`.zip`）复制到另一台电脑的固定位置，
在 **插件 → 添加插件** 中安装并启用即可。注意本地安装是指向该目录的链接，安装后
不要删除或移动它。深色偏好、字号和字体设置不在插件里，需要在
**设置 → 通用 → 外观** 中单独设置：正文/代码/终端字号 `14`，代码和终端字体
`Consolas, Courier New, monospace`。
