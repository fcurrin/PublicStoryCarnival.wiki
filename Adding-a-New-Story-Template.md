## Overview

The `templates.html` file and the `picker.js` `story.js` and `planner.js` scripts are used to read a specially-formatted text file for each story template and from that file add image assets to Zim.js `Page` objects. These Page objects are contained in a `Pages` object which is added to a Zim.js `Stage` object which is attached to an html Canvas element. For more information on Zim.js, read the [docs](https://zimjs.com/docs.html).

Regardless of template, users will pick a setting for the story and 4 characters.

### Backgrounds

We currently have 4 options for settings (defined in picker.js as Background objects):

- Island
- Space
- Woods
- House

Each Background object contains the following information:

- `name`: an identifier to distinguish this Background from others (e.g., "island")
- `setting`: the text substituted into a template when `[setting]` is specified, associated with `innerImg` (e.g., "on an island")
- `background`: the text substituted into a template when `[background]` is specified, associated with `outerImg` (e.g., "the seven seas")
- `outerImg`: the image used as a background for pages which specify `INT` in the text file script, generally the "interior" setting (on the island vs. at sea, on the moon vs. in space, inside the house vs. outside the house)
- `innerImg`: the image used as a background for pages which specify `EXT` in the text file script, generally the "exterior" setting (at sea vs. on the island, in space vs. on the moon, outside the house vs. inside the house)

### Characters

We currently have 5 options for characters (defined in picker.js as Character objects):

- Cat
- Dog
- Monkey
- Horse
- Bear

Each Character object contains the following information:

- `id`: an identifier for the character (in English only)
- `name`: the text that should be substituted in for `[Character 1]` (or a differently indexed character, depending on context); reflects translation based on locale
- `image`: the name of an image file depicting the character (other images follow a set naming convention like `[id]_[expression]` for different facial expressions for each character); explained in more detail below
- `voice`: the base AWS Polly voice used for a character (e.g., Cat's voice in English is "Justin"); was used in earlier versions of the system but is likely obsolete now.
- `hasTail`: boolean indicating whether to layer a tail image asset when adding the character to a page (behind the character's body, clothing, and head); Cat and Monkey have visible tails, the rest do not currently

### Other Objects

The templates also ask users to make selections for other types of objects that appear in the story. Currently, we have 13 object types defined:

- Food
  - Fish
  - Apple
  - Candy
- Meal
  - Cupcake
  - Donut
  - Sushi
  - Hamburger
  - Ice Cream
- Method
  - Catch
  - Look for
- Vehicle
  - Spaceship
  - Car
  - Boat
- Problem
  - Problem with the engine
  - Storm
- Shelter
  - Only one option currently, not presented to users as a choice but used to depict a shelter in scenes
- Decoration
  - Only one option currently, not presented to users as a choice but used to depict balloons in scenes
- Entertainment
  - Only one option currently, not presented to users as a choice but used to depict basketballs in scenes
- Event
  - Party
  - Basketball game
  - Dance
- Activity
  - Playing Ball
  - Dancing
- Furniture
  - Chair
  - Table
- Sound Effect
  - Rustling
  - Whoosh
  - Goldfinch
- MiniBird
  - Only one option currently, not presented to users as a choice but used to depict MiniBird in scenes

Each Object object contains the following information:

- `type`: the text that appears in template scripts that should be replaced by the specific object selected by the user (e.g., "meal")
- `name`: the text that is substituted in place of `[type]` (e.g., "sushi"); sensitive to translation
- `img`: the name of an image file that represents the object; displayed to users when making their selections

## To Add a New Template

### Step 1: Write the Script Text File

The text file scripts are formatted as follows for each page of the story (except the last 4 pages):

- **Line 1:** Page #
  - Indicates the page number, starting at 1
- **Line 2:** INT/EXT
  - Indicates whether the "interior" or "exterior" background image should be used on this page. For example, the "Explore" template uses "EXT" on pages before the crash and "INT" on pages after the crash.
- **Lines 3-17:** LOCATION: \[type\], \[Character #\]
  - There is one line per location on the page. 12 of these divide the page up into a 3 by 4 grid, as shown in the image below.
  - <img width="1280" alt="Grid" src="https://github.com/user-attachments/assets/427ab683-809d-4e96-a0d4-d937a74cd0d6">
  - CENTER positions an object in the center of the page and scales it to the entire page. For example, this is used in the "Explore" template to position the vehicle so it takes up the whole page.
  - TOP positions an object in the top 2/3 of the page and centers it there. It is used in the "Noise" template when MiniBird is introduced.
  - BOTTOM positions an object in the bottom 2/3 of the page and centers it there. This is useful when the focus should be on a single character.
  - In square brackets, indicate the type of object that should appear at a location. For example, \[meal\] should be used if in the story a cupcake/donut/sushi/hamburger/ice cream should display there based on the user's initial selection.
  - Character 1-4 are selected by the user at the beginning and preserve the order in which users select them. The first character a user selected will be slotted in for \[Character 1\] and so on. Characters' outfits are determined by the setting (e.g., space suits in the space setting).
  - Characters' facial expressions can be specified in the script as follows: \[Character 1_surprised\]. These options include:
    - neutral (default if nothing is specified in the script)
    - annoyed
    - confused
    - cry
    - sad
    - worried
    - surprised
    - smile
    - sleep
    - looking
  - If a character is supposed to be holding an object, that can be indicated as follows: \[Character 2, meal-held\]. This scales the object down and positions it over the character's hand.
  - If multiple objects appear on a line, they are layered in the same location starting from left to right. For example, `BOTTOM: [decoration], [Character 1]` would produce something that looks like this (depending on user selections)
  - ![Screenshot 2024-07-29 131346](https://github.com/user-attachments/assets/66dc6c21-0a3f-4bfc-a2dc-18c3e89a77d2)
  - If no objects appear after the colon, that location is left alone.
- **Line 18:** Speaker: Line
  - This indicates who should speak on this page (Character 1-4, Narrator, or MiniBird) and what they say. If the line changes based on a user choice, indicate the object type where needed. For example: `Narrator: [Character 2] helped [Character 1] make [meal] and set everything up.`
  - The code will split this line based on the options marked in square brackets and look for mp3 files that match the naming convention (for example) NarratorEvent1.mp3, NarratorEvent2.mp3, NarratorEvent3.mp3, and NarratorEvent4.mp3 (assuming this is the first time the narrator speaks in the Event story). Specific choice-related mp3s (for example, Cat.mp3, Dog.mp3, and sushi.mp3) will be played in between these files as called upon.
  - For lines spoken by specific characters (e.g., `Character 3: I am great at finding things. I can find [food] at the store, but I will need a way to get there.`), the naming convention looks like BearEvent1.mp3, BearEvent2.mp3, Bear fish.mp3 (again depending on the user's choices).

The last 4 pages are the role pages -- each character describes their role. These pages follow a set format so require less information. These pages contain:

- **Line 1:** Page #
- **Line 2:** role: RoleName (e.g., Dreamer, Builder, etc.)

This allows roles to be reused across stories easily.

**Store this text file (say, Story.txt) in the `/assets` folder.**

**You will need a separate text file for the Spanish version of the script.**

### Step 2: Prepare the Audio Files

There are 3 separate counters used for audio in the stories: one for lines spoken by the narrator, one for lines spoken by MiniBird, and one for lines spoken by all other characters.

Using the directions for [[adding a premade story|Adding-a-New-Premade-Story]], generate all the audio spoken by the narrator following the naming convention NarratorStory1, NarratorStory2, ..., all the audio spoken by MiniBird following the naming convention MiniBirdStory1, MiniBirdStory2, ..., and all the audio spoken by the remaining characters following the naming convention CatStory1, CatStory2, ... (Remember, Cat/Dog/Monkey/Bear/Horse can each be any of the characters in the story, so this means recording every line for each character for each of these voices. The code will sort through which number aligns with which role.

If new objects are used in this story (for example, let's pretend we're adding "crayon"), record the narrator and each character pronouncing each of them following the naming convention crayon.mp3, Cat crayon.mp3, ...

If new roles are used in this story, record each character saying the description of the role (for example, "I am the artist. I do things creatively.") and name it according to the convention CatArtist.mp3, DogArtist.mp3, etc.

**Store these files in `assets/en`.**

### Step 3: Add New Image Files

If new assets were introduced, add these to the /assets folder.

### Step 4: Edit the Code

1. In `scripts/picker.js`, add the file names for any new images to the list of image assets in the `new Frame` assignment.
2. Add corresponding objects for each of these new story objects to the list in the `var objects` declaration, following the convention set by the existing objects (e.g., `{type:artSupplyType, name:crayonObj, img:"crayon.png"}`. We will define the variables `artSupplyType` and `crayonObj` later.
3. Add a placeholder variable name to the list of `stories`, again matching the convention set by the others (e.g., `myStory`).
4. There are two spots in `scripts/picker.js` that contain code setting variables based on the selected story. Look for these:

```
else if (story == planAnEvent){
  fname = eventTemplateScript;
  title = "Plan an Event";
}
```

5. Add a matching block to both of these spots for your story. For example:

```
else if (story == myStory){
  fname = myStoryScript;
  title = "My Story";
}
```

6. In `scripts/planner.js`, add corresponding entries for each new role to the list in the `var roles` declaration, following the convention set by the existing items (e.g., `{name:"Artist", text:"I am the artist. I do things creatively."}`. Add the translated version of each of these as their own item.
7. Add a placeholder variable name to the list of `stories`, again matching the convention set by the others (e.g., `myStory`).
8. In `views/templates.html` define the variables we used in the previous steps. All of these require text to be inserted dynamically with i18n based on the language. For this example story, we would add, for example:

- `const myStory = '<%= __("My Story") %>';`
- `const myStoryScript = '<%= __("Story Template Script") %>';`
- `const crayonObj = '<%= __("crayon") %>';`
- `var artSupplyType = '<%= __("art supply") %>';`

8. Finally, add each of these new items to the dictionary files: `dicts/en.js` and `dicts/es.js`. For our example, this might look like:

- `dicts/en.js`:
  - `"My Story":"My Story",`
  - `"Story Template Script":"Story",` _(This should match the name of the txt file)_
  - `"crayon":"crayon",`
  - `"art supply":"art supply"`
- `dicts/es.js`:
  - `"My Story":"Mi Cuento",`
  - `"Story Template Script":"Cuento",`
  - `"crayon":"lápiz de color",`
  - `"art supply":"suministro de arte"`

### Step 5: Add the Voice Agent Speech Prompts
In `views/voiceAgent.html`, find the switch for the template story speech suggestions. Look for:
```
case "What is That Noise?":
  expandOptions = ["Hey, friends! I feel better already. Let\'s go explore.", "Is it ok if I stay with you from now on?", "Are there other birds who live here?", "Can you show me how to do some of your favorite things?"];
  expandRole1Options = [characters[0] + ", what do you like to make for breakfast?", characters[0] + ", do you make any recipes using birdseed?", characters[0] + ", do you need any ingredients from the store?", characters[0] + ", is there any more " + objects[types.indexOf("meal")] + " left over?"];
  expandRole2Options = [characters[1] + ", can you help me find other birds like me?", characters[1] + ", can you show me around?", characters[1] + ", can you find toys that I could play with?", characters[1] + ", can you search for a tree where I could perch?"];
  expandRole3Options = [characters[2] + ", could you build a bedroom for me?", characters[2] + ", could you build a bed for me?", characters[2] + ", could you build toys for me to play with?", characters[2] + ", can you build a car that I could use to get around?"];
  expandRole4Options = [characters[3] + ", can you check on my wing and see how it\'s doing?", characters[3] + ", can you show me some stretches I could do to keep my wing strong?", characters[3] + ", can you unbandage my wing yet?", characters[3] + ", how long will it take until my wing is all better?"];
  replayOptionsNext = ['<%= __("*bird sound*") %>', '<%= __(characters[1]) %>' + '<%= __(", you found me!") %>', '<%= __(characters[1]) %>' + '<%= __(", can you find the way back to safety?") %>', '<%= __("Hello friends. My name is MiniBird. I have traveled a long way and I am very tired and hungry.") %>', '<%= __(characters[0]) %>' + '<%= __(", I am very hungry. Can you make me something to eat?") %>', '<%= __(characters[0]) %>' + '<%= __(", can you make some ") %>' + objects[types.indexOf("meal")] + '<%= __(" for me?") %>', '<%= __(characters[1]) %>' + '<%= __(", can you find ingredients for ") %>' + '<%= __(characters[0]) %>' + "?", '<%= __(characters[2]) %>' + '<%= __(", can you build me a ") %>' + objects[types.indexOf("furniture")] + "?", '<%= __("I have been flying for so long that my wings feel sore.") %>', '<%= __(characters[3]) %>' + '<%= __(", can you take a look at my wing?") %>', '<%= __("Ow! ") %>' + '<%= __(characters[3]) %>' + '<%= __(", my wing hurts.") %>', '<%= __(characters[3]) %>' + '<%= __(", does my wing need a bandage?") %>', '<%= __(characters[1]) %>' + '<%= __(", are you as good at hiding as you are at finding?") %>', '<%= __(characters[1]) %>' + '<%= __(", can you find materials for ") %>' + '<%= __(characters[2]) %>' + "?", '<%= __(characters[1]) %>' + '<%= __(", can you find medical supplies for ") %>' + '<%= __(characters[3]) %>' + "?", '<%= __(characters[3]) %>' + '<%= __(", can you clean my wing before you put the bandage on?") %>', '<%= __(characters[3]) %>' + '<%= __(", can you bandage up my wing?") %>', '<%= __(characters[3]) %>' + '<%= __(", thank you! My wing feels better already.") %>', '<%= __(characters[0]) %>' + '<%= __(", the ") %>' + objects[types.indexOf("meal")] + '<%= __(" smell delicious!") %>', '<%= __(characters[0]) %>' + '<%= __(", I have never eaten such yummy ") %>' + objects[types.indexOf("meal")] + '<%= __(" before!") %>', '<%= __(characters[0]) %>' + '<%= __(", what do you use to make the ") %>' + objects[types.indexOf("meal")] + "?", '<%= __(characters[0]) %>' + '<%= __(", thank you! I am so full.") %>', '<%= __(characters[2]) %>' + '<%= __(", what is the ") %>' + objects[types.indexOf("furniture")] + '<%= __(" made out of?") %>', '<%= __(characters[2]) %>' + '<%= __(", can you put me on the ") %>' + objects[types.indexOf("furniture")] + "?", '<%= __(characters[2]) %>' + '<%= __(", thank you for building me this ") %>' + objects[types.indexOf("furniture")] + "!", '<%= __(characters[2]) %>' + '<%= __(", I could fall right asleep on this ") %>' + objects[types.indexOf("furniture")] + ".", '<%= __(characters[2]) %>' + '<%= __(", can you tuck me in with a blanket?") %>', '<%= __("Thank you for taking me in and taking care of me!") %>', '<%= __("I am going to rest now. I am very sleepy.") %>'];
  replayOptionsPrev = [];
  break;
```

Add speech suggestions for your own story following this format.

Now your template should be added. Some iteration and tweaking may be required, especially if you are adding a bunch of new objects or want to use existing backgrounds or other assets in new ways.