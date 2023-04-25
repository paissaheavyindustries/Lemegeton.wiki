## Lemegeton

Lemegeton is a Dalamud plugin which is geared to be your ultimate ingame companion. With a wide variety of helpful features for all kinds of content, from day to day usage to ultimate raiding, you'll never want to queue into an instance or leave home without it!

The plugin is nearly standalone and does not require ACT, Telesto, or anything else to operate aside from Dalamud, which you already have anyway because who isn't using Quicklauncher? It's very easy to set up and manage, and requires no configuration out of the box - aside from you simply turning on the things you want to use for yourself. 

Benefits:

- Lemegeton does not require anything else except Dalamud, severely reducing points of failure and making operations much more reliable and stable
- Lemegeton has access to full game state and process, and can access a wide variety of data on itself and even manipulate the game freely, allowing it to provide you with more robust and reliable feature set
- Lemegeton includes a miniparser of its own and downloads opcodes from the Internet, meaning that it's zero maintenance for you, and regular patches do not deter it for long - it's likely to be operational before servers are up as long as Dalamud is operational! There is no longer need to wait for ACT plugin to update.
- Lemegeton is all about clarity and easy of use, and completely demolishing the barrier to entry to features such as automarkers

Note that Dalamud will still be offline for a moment after patches, as its developers will be checking that everything is still fine. This delay is for your safety and to guarantee the stability of the game and Dalamud, although if you really want to, it's possible to bypass the delay and get plugins operational right after a patch launch with a special beta key you enter into Dalamud. This is not a supported option though and you will run a risk of considerable game instability!

## Installing

You will find the plugin in my Dalamud plugin repository at https://github.com/paissaheavyindustries/Dalamud-Repo! Follow the instructions there on how to use the repository.

## Updating

You don't need to worry about manually updating - you will get update notifications directly ingame!

## Contributing

Lemegeton is open for all kind of contributions!

-todo-

## Discord server

Lemegeton has a publicly available [https://discordapp.com/ Discord] server for announcements, suggestions, and questions related to the plugin. Feel free to join at: https://discord.gg/6f9MY55

You'll find me (Locrian Mode#2318) in there as well, but please note that I may not be able to answer questions most of the time. It's best if you ask your questions in the #questions channel!

## Troubleshooting

- First check that there are no complaints on the Status tab or any other clear signs (:FFcross::dc:) of trouble - this will already check for some common cases of misconfiguration and potential issues:

![](https://cdn.discordapp.com/attachments/1095612659711356958/1096355475391524864/image.png)

- You can try to check `/xllog` if any obvious orange warnings or red errors stand out. You can filter the log to just include Lemegeton's events through the magnifier button:

![](https://cdn.discordapp.com/attachments/1095612659711356958/1098856456633204856/image.png)

- Hop over to the Discord server and ask! When you are asking about a problem, you may be asked to generate a snapshot of your Lemegeton configuration and copy paste it together with your question. The snapshot does not include any identifiable information, and it may look like a bunch of random characters, but that's perfectly normal. You can generate the snapshot like this:

![](https://cdn.discordapp.com/attachments/1095612659711356958/1096339673674158150/image.png)

- You may also be asked to provide your `dalamud.log`. If this is the case, the file can be found in `%appdata%\XIVLauncher`. This does not include any identifiable information, but it does include information about all plugins you have installed and in use.