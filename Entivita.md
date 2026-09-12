<html><head></head><body><h1>Entivita</h1><p><strong>Entivita</strong> is a lightweight Fabric client-side mod for Minecraft that adds customizable health indicators above living entities.</p><h2>Overview</h2><p>Entivita displays health information for players, mobs, and animals directly above their entities.</p><p>The mod is designed to be:</p><ul><li><p>Lightweight</p></li><li><p>Client-side</p></li><li><p>Configurable</p></li><li><p>Compatible with Fabric</p></li><li><p>Easy to customize</p></li></ul><h2>Features</h2><h3>Health Indicators</h3><p>Entivita can display heart indicators above living entities based on their current health.</p><p>Supported entities include:</p><ul><li><p>Players</p></li><li><p>Hostile mobs</p></li><li><p>Passive mobs</p></li><li><p>Animals</p></li><li><p>Other living entities</p></li></ul><h3>Heart Rendering</h3><p>The health indicators use custom heart textures and can be configured to change their appearance and position.</p><p>Available options include:</p><ul><li><p>Heart size</p></li><li><p>Heart HUD offset</p></li><li><p>Heart stacking</p></li><li><p>Rendering toggle</p></li></ul><h3>Configuration</h3><p>Entivita provides configuration options through <strong>Mod Menu</strong>.</p><p>You can customize:</p>
Option | Description
-- | --
Rendering | Enable or disable health indicators
Heart Stacking | Control how hearts are arranged
Heart Offset | Move the health indicators vertically
Heart Size | Change the size of the heart indicators

<p>All keybindings can be changed through Minecraft's <strong>Controls</strong> menu.</p><h2>Languages</h2><p>Entivita supports localized text through Minecraft's language system.</p><p>Currently available languages:</p><ul><li><p>English (<code>en_us</code>)</p></li><li><p>Russian (<code>ru_ru</code>)</p></li></ul><p>Language files are located in:</p><pre><code class="language-text">src/main/resources/assets/entivita/lang/
</code></pre><h2>Installation</h2><h3>Requirements</h3><ul><li><p>Minecraft <strong>26.2</strong></p></li><li><p>Fabric Loader <strong>0.19.3 or newer</strong></p></li><li><p>Java <strong>25 or newer</strong></p></li><li><p>Fabric API</p></li><li><p>Mod Menu <em>(optional, for configuration)</em></p></li></ul><h3>Installation Steps</h3><ol><li><p>Install Fabric Loader.</p></li><li><p>Install Fabric API.</p></li><li><p>Download the latest Entivita release.</p></li><li><p>Place the <code>.jar</code> file into your Minecraft <code>mods</code> folder.</p></li><li><p>Launch Minecraft using the Fabric profile.</p></li></ol><h2>Configuration</h2><p>Entivita can be configured through Mod Menu.</p><p>Open:</p><pre><code class="language-text">Mods → Entivita → Configure
</code></pre><p>From there you can change the available rendering settings.</p><h2>Project Structure</h2><pre><code class="language-text">entivita/
├── src/
│   ├── client/
│   │   └── java/
│   │       └── www0abdb/
│   │           └── oss/
│   │               └── entivita/
│   └── main/
│       └── resources/
│           └── assets/
│               └── entivita/
│                   └── lang/
│
├── build.gradle.kts
├── gradle.properties
├── settings.gradle.kts
└── README.md
</code></pre><h2>Development</h2><p>Clone the repository:</p><pre><code class="language-bash">git clone https://github.com/www0abdb-oss/entivita.git
cd entivita
</code></pre><p>Build the project:</p><pre><code class="language-bash">./gradlew build
</code></pre><p>The generated JAR files can be found in:</p><pre><code class="language-text">build/libs/
</code></pre><h2>Contributing</h2><p>Contributions, bug reports, and suggestions are welcome.</p><p>Before submitting a pull request:</p><ol><li><p>Make sure the project builds successfully.</p></li><li><p>Test the changes in Minecraft.</p></li><li><p>Keep the implementation lightweight.</p></li><li><p>Follow the existing project structure and coding style.</p></li></ol><h2>License</h2><p>Entivita is licensed under the <strong>Apache License 2.0</strong>.</p><p>See the <code>LICENSE</code> file for the full license text.</p><h2>Links</h2><ul><li><p><a href="https://github.com/www0abdb-oss/entivita">GitHub</a></p></li><li><p><a href="https://modrinth.com/mod/entivita">Modrinth</a></p></li></ul><h2>Author</h2><p>Created and maintained by <strong>www0abdb-oss</strong>.</p></body></html># Entivita

**Entivita** is a lightweight Fabric client-side mod for Minecraft that adds customizable health indicators above living entities.

## Overview

Entivita displays health information for players, mobs, and animals directly above their entities.

The mod is designed to be:

* Lightweight
* Client-side
* Configurable
* Compatible with Fabric
* Easy to customize

## Features

### Health Indicators

Entivita can display heart indicators above living entities based on their current health.

Supported entities include:

* Players
* Hostile mobs
* Passive mobs
* Animals
* Other living entities

### Heart Rendering

The health indicators use custom heart textures and can be configured to change their appearance and position.

Available options include:

* Heart size
* Heart HUD offset
* Heart stacking
* Rendering toggle

### Configuration

Entivita provides configuration options through **Mod Menu**.

You can customize:

| Option         | Description                             |
| -------------- | --------------------------------------- |
| Rendering      | Enable or disable health indicators     |
| Heart Stacking | Control how hearts are arranged         |
| Heart Offset   | Move the health indicators vertically   |
| Heart Size     | Change the size of the heart indicators |

## Controls

Entivita provides configurable keybindings for quickly changing settings in-game.

| Keybinding               | Description                      |
| ------------------------ | -------------------------------- |
| Toggle Health Indicators | Enable or disable rendering      |
| Toggle Heart Stacking    | Enable or disable heart stacking |
| Raise Heart HUD          | Increase the vertical offset     |
| Lower Heart HUD          | Decrease the vertical offset     |
| Increase Heart Size      | Increase heart size              |
| Decrease Heart Size      | Decrease heart size              |

All keybindings can be changed through Minecraft's **Controls** menu.

## Languages

Entivita supports localized text through Minecraft's language system.

Currently available languages:

* English (`en_us`)
* Russian (`ru_ru`)

Language files are located in:

```text
src/main/resources/assets/entivita/lang/
```

## Installation

### Requirements

* Minecraft **26.2**
* Fabric Loader **0.19.3 or newer**
* Java **25 or newer**
* Fabric API
* Mod Menu *(optional, for configuration)*

### Installation Steps

1. Install Fabric Loader.
2. Install Fabric API.
3. Download the latest Entivita release.
4. Place the `.jar` file into your Minecraft `mods` folder.
5. Launch Minecraft using the Fabric profile.

## Configuration

Entivita can be configured through Mod Menu.

Open:

```text
Mods → Entivita → Configure
```

From there you can change the available rendering settings.

## Project Structure

```text
entivita/
├── src/
│   ├── client/
│   │   └── java/
│   │       └── www0abdb/
│   │           └── oss/
│   │               └── entivita/
│   └── main/
│       └── resources/
│           └── assets/
│               └── entivita/
│                   └── lang/
│
├── build.gradle.kts
├── gradle.properties
├── settings.gradle.kts
└── README.md
```

## Development

Clone the repository:

```bash
git clone https://github.com/www0abdb-oss/entivita.git
cd entivita
```

Build the project:

```bash
./gradlew build
```

The generated JAR files can be found in:

```text
build/libs/
```

## Contributing

Contributions, bug reports, and suggestions are welcome.

Before submitting a pull request:

1. Make sure the project builds successfully.
2. Test the changes in Minecraft.
3. Keep the implementation lightweight.
4. Follow the existing project structure and coding style.

## License

Entivita is licensed under the **Apache License 2.0**.

See the `LICENSE` file for the full license text.

## Links

* [[GitHub](https://github.com/www0abdb-oss/entivita)](https://github.com/www0abdb-oss/entivita)
* [[Modrinth](https://modrinth.com/mod/entivita)](https://modrinth.com/mod/entivita)

## Author

Created and maintained by **www0abdb-oss**.