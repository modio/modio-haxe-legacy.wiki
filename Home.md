Welcome to the mod.io [Haxe wrapper](https://apps.mod.io/haxe-wrapper) wiki! It wraps the [mod.io SDK](https://apps.mod.io/sdk) available on [Github](https://sdk.mod.io). It's currently compatible with Windows 32 bits, Linux 64 bits, and Mac OS. The wrapper still does not cover all the functionality the SDK provides yet but it's ready to offer fundamental mods support for your games. The mod.io's [getting started guide](https://apps.mod.io/guides/getting-started) is a good place to start if you are completely new to [mod.io](https://mod.io/) and it's [API](https://docs.mod.io/#getting-started).

The wrapper simplifies the mod.io integration, working as an intermediary. However, this can also be achieved by using the API directly or by using engine specific plugins, for more information visit our [implementation options](https://docs.mod.io/#implementation).

# Table of Contents

* [[Home]]
* [[Getting Started]]: Setup mod.io Haxe Wrapper into your Haxe game.
* **Methods**
  * [[Initialization and process]]: Initialize the Haxe Wrapper before accessing the functionality.
  * [[User Authentication]]: Login using our simple email authentication flow.
  * [[Mods]]: Browse, Download, create, update and delete mods.
  * [[Modfiles]]: Upload and edit modfiles.
  * [[Subscriptions]]: Subscribe and unsubscribe from mods.
  * [[Me]]: Query games and mods related to the authenticated user.
  * [[Downloads]]: Install, uninstall and manage the mod download queue.
  * [[Uploads]]: Track the upload process.
* **Schemas:** List of all Haxe Dynamic objects representing mod.io schemas.
  * [[Avatar object]]
  * [[Download object]]
  * [[Error object]]
  * [[Filehash object]]
  * [[Image object]]
  * [[InstalledMod object]]
  * [[Logo object]]
  * [[Media object]]
  * [[MetadataKVP object]]
  * [[Mod object]]
  * [[Modfile object]]
  * [[QueuedModDownload object]]
  * [[QueuedModfileUpload object]]
  * [[Response object]]
  * [[Stats object]]
  * [[Tag object]]
  * [[User object]]
* **Creators:** Customizables that help us creating filters and objects.
  * [[ModCreator]]
  * [[ModfileCreator]]
* **Editors:** Customizables that help us editing objects.
  * [[ModEditor]]
* **Constants:** Values expected as parameters or returned by the Wrapper.
  * [[API Access option]]
  * [[Community option]]
  * [[Curation option]]
  * [[Debug level]]
  * [[Environment]]
  * [[Event type]]
  * [[Filter type]]
  * [[Maturity option]]
  * [[Mod state]]
  * [[Mod visibility]]
  * [[Presentation option]]
  * [[Revenue option]]
  * [[Report type]]
  * [[Status]]
  * [[Submission option]]
* [[Building]]: Learn how to build mod.io Haxe wrapper from source.