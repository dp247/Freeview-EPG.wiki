# Basics
## What
This project provides a 48-hour guide for UK free-to-air TV and radio stations, primarily targeting channels available on Freeview/Freesat/FsfS (or other online services).

## Why
It was mainly born out of my own personal need for an EPG solution. After the big IPTV repository shutdown, the only options seemed to be either having no data or paying for too much data, so I created my own solution.

## How
Magic. Well.. actually, the workings of this project is very similar to how the IPTV/epg project worked - it employs the same kind of channel list, but the EPG scrapers and generator were written by me instead. Each channel in the list essentially has a source, which is paired to a scraper to get data, then formatted and output into one big EPG file.

---

# Further questions
## Can you add [insert channel name]?
That depends. If the channel is free to air on a UK TV/FAST service, then probably yes. If the channel requires some sort of subscription or premium package, then no. All requests are checked first and are not guaranteed to be added. If you would like to have a channel added, please use the [channel request](https://github.com/dp247/Freeview-EPG/issues/new?assignees=&labels=channel&projects=&template=channel-request.md&title=%5BChannel+request%5D) form.

## Why is the EPG only 48 hours?
A couple of reasons: my own personal preference, since I only use the data to watch and not record; and to conserve things like GitHub Actions runtime and EPG file size, since the file can be about 8-10MB and takes up to 10 minutes to generate.
## Can you make it longer?
Currently, no. In the future, I _might_ increase the automatic EPG file to 72 hours, but that's not something I've decided on yet. 

I do plan on releasing a branch that allows users to self-run the tool with support for up to 7 days of generation and custom channel lists (and documentation of course), meaning the only thing the end user would have to do would be finding a way to run it automatically, either in the cloud or locally. This branch has no timescale though at the moment.

## How can I contact you?
Either open an issue, or find me on [Discord](https://discord.com/users/367733150710759424).