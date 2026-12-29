# SantaArmor — Paper 1.21.11

This project is configured for **Paper 1.21.11** and **Java 21**.

## Build the plugin with GitHub Actions

1. Create a new GitHub repository.
2. Upload the contents of this folder, including the hidden `.github` folder.
3. Open the repository's **Actions** tab.
4. Open the **Build plugin** workflow and wait for it to finish successfully.
5. Download the `SantaArmor-1.21.11` artifact and unzip it. The plugin JAR will be inside.

## Install

Put the resulting JAR in the Paper server's `plugins/` folder and restart the server.

Then use `/santa give` as an operator to receive the full set.

## Important

This is a Paper plugin, not a Spigot/Bukkit guarantee. It has been configured for Paper 1.21.11, but should be tested on a disposable test server before being used on a live world. Back up the world first.

The separate resource pack must also be converted to the resource-pack format supported by the exact 1.21.11 client before distributing it. The original pack supplied with this project targets a newer format and is not bundled as a ready-to-use 1.21.11 pack.
