# Usage

[TODO: split this up into more pages]

App performance is kinda suboptimal right now, it's a work in progress. Data will almost certainly load faster if you are using a local database. Pages will take a little while to render when you first go to them after running the app, but should load more quickly thereafter. Some changes to data can take a little while to show up, and loading state is not always clear on new pages; be patient.

In many places, if you enter incorrect/incomplete data, it may crash the application or be difficult to fix without manually going into the database.

## Overview

[screenshots, subsections]

Most things should be self-explanatory. I've included a few video tutorials for basic functions - adding podfics/recording sessions/events/podficcers. (also VT)

[explain inline edit vs. full edit]

[explain podfics, chapters, sections, recording sessions, events, podficcers, vt]

### Posting

[TODO: explain HTML page, HTML generation, posting helper userscript]

### Voiceteams

[insert screenshots]

Make sure to hit the "Save Data" button after making changes, as they are not automatically updated.

Do not change anything in the bottom row on the Rounds page, it's a summary row and will show points.

You can link a podfic to a Voiceteam challenge and project if you select a configured Voiceteam from the list of events. However, the information beyond which Voiceteam a podfic is for isn't used currently (though some stats or functionality around that will be added at a future point).

### Schedule

This is a very in-progress page. Currently, if you set a deadline on a Voiceteam round or a part, it will automatically create an event to show up on the schedule so you can track what needs to be worked on. Any parts marked as "Submitted" will automatically not be shown.

COMING SOON: Manually creating scheduled events and being able to set deadlines on podfics and chapters.

## Work Metadata

Metadata can be pulled from AO3 either when creating/editing a podfic or from a script later, so you don't have to manually specify things like wordcount, author, fandom, rating, chapter data, etc.

To fetch user-locked works, an AO3 login provided to the application is needed. You'll need to put the AO3 username and password in the environment variables, as explained in the [TODO: link] environment variables section

There's a couple of metadata fields that aren't shown in the podfic form but are used in stats/will be used in stats later.

### Metadata Concepts

#### Mapping

When asking to "map" relationships/fandoms/characters, this is asking if you want to provide a different name to be displayed and used for these AO3 tags - often useful for very long tag names or if you want to use a smushname for a ship. The original tag will not be displayed anywhere in the application, only what you enter for the mapped name. Every time you pull the metadata for a fic with this tag, it will automatically use your mapped name. This is also useful for fandoms that have multiple tags; if you set the same mapped name for multiple tags, they'll automatically go under that same fandom.

#### Fandom categories

Use these fandom categories however you like. The intent and my personal usage is to indicate the genre or media type of the fandom (e.g., Books, CDramas, Anime & Manga, etc.) When selecting a fandom from the dropdown on a podfic form, they will be grouped under the fandom categories.

### In-app metadata fetching

After entering an AO3 url, hit the "Fetch AO3 Metadata" button. Loading may take a while, especially for user-locked works. A dialog will pop up with information pulled, allowing for selecting characters/relationships and creating a new author if they don't already exist. All the information can be edited. When finished, hit "Submit" and the information will be filled in the podfic form. Any fields that you don't want to add to the information about the podfic can be removed with the "X".

IMPORTANT NOTE: The Rating and Category fields may not visually update, but they do have the relevant values. This will be fixed at a future point.

### Manual script

Metadata can be pulled from AO3 while filling out a podfic form in the application. However, you can also run a manual script if you want to deal with it later for whatever reason.

To run the script:

- Check the "Pull metadata from AO3 later" checkbox when creating a new work/podfic
- Make sure you have Python 3.x installed. Know whether it's run with `python` or `python3`. (On Windows, it should be `python`, on Linux it will probably be `python3`. I don't know for Macs.) Install the required packages for the script by running `pip install -r requirements.txt`.
- The script will automatically try to log in to AO3 so it is able to view restricted works. To do this, it needs your username and password, which you can set as explained in the (TODO: link) environment variables section of the setup section. This can be a little slow, it's fine.
  - The way the login works has been known to break sometimes; if it's not working, try again or try later, remove the login if it's not needed, and feel free to open an issue on GitHub if the problem persists. COMING SOON: being able to read metadata from a downloaded HTML file.
  - If you don't want to log in for whatever reason, you can remove the part of the script that logs in. Find the line in `src/scripts/update_metadata.py` (TODO: link) that reads `login()` (currently line 273; this may not be up to date) (NOT the line that reads `def login():`) and add `#` to the front of it. Remove the `#` if you want to restore login functionalities.
- Run the update metadata script - `npm run update-metadata` for `python`, `npm run update-metadata-3` for `python3`.
  - Make sure to run the script from the root folder, may not work otherwise
- This script will run through all of the works in the database that need their metadata updated and fetch the data from AO3. There are a few prompts as it runs, which should be relatively self-explanatory but are explained here:
  - It will ask for a fandom category if there is not one provided, and either link it to an existing category if you enter the name exactly or create a new one.
  - It will ask for confirmations/corrections on main characters and main ships. Enter "Gen" if there is no main ship or platonic relationship you want to record.
  - When asking to "map" relationships/fandoms/characters, this is asking if you want to provide a different name to be displayed and used for these AO3 tags - often useful for very long tag names or if you want to use a smushname for a ship. The original tag will not be displayed anywhere in the application, only what you enter for the mapped name.
  - Mapped tags will be printed out at the end after the script has finished updating all metadata. If you wish to keep using these mappings automatically, paste them into the correct locations in `tag_mappings.json`, and the script will use them automatically and not prompt you again.
  - If the fic has chapters, it will ask if you want to fetch the chapters; this will fetch all chapters and chapter names, along with word counts.
- When the script has finished running, all the fics for which you checked that box will have updated metadata. If you need to update metadata again, edit the podfic and check the box again before running the script so they will be marked as needing it.
  - If the script crashes, all the works that were completely updated before the crash should have these changes saved. Anything partially done will not be saved. Tag mapping also will not be displayed.
