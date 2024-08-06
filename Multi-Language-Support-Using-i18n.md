Implementation of the JavaScript internationalization API, 'i18n' to allow StoryCarnival to switch between English and Spanish. Library documentation found [here](https://github.com/jeresig/i18n-node-2)

## Initialization of i18n in app.js

1. Loading the i18n module
```
var i18n = require('i18n-2');
```
2. Initializing the use of the module using expressBind
```
i18n.expressBind(app, {
    // setup some locales - other locales default to en silently
    locales: ['en', 'es'],
    directory: path.join(__dirname, '.locales'),
    session: true
});
```
* The expressBind() functionattaches the i18n property to the express request object.
* Here we define the locales we are supporting, the path to find the dictionaries, and specify that we want to use a session variable to keep track of the locale.
3. Defining behavior with each request
* Use `app.use` to define how the locale should be set for each request. We check for a query string, use `req.i18n.setLocaleFromQuery();` if there is one, use `req.i18n.setLocaleFromSessionVar();` if there is a session variable, and otherwise default to English.

## Dictionaries holding the translations

* I18n utilizes dictionaries to hold the translations
* .locales/en.js: English dictionary
* .locales/es.js: Spanish dictionary
* Both dictionaries have the exact same keys and different values. The language selected by the user dictates what dictionary to use to look up values.
* The majority of keys are english words or phrases written in full, and in en.js if the key is a word or phrase the value is the same as the key. In es.js, the value is the exact Spanish translation of the key.
### Special Cases of Key/Value Pairs:
1. Certain variables, file paths, and query strings are used as key/value pairs in both dictionaries (see the [section on premade stories](https://research-git.uiowa.edu/story-carnival/story-carnival-app/-/wikis/Multi-Language-Support-Using-i18n#for-premade-audioslides) for an example). 
2. Certain phrases or paragraphs had their keys condensed into a string that matched its use (e.g., story descriptions found on the home page had keys condensed into "IntroDescript" or "BirthdayDescript"). This was done to improve the readability of the code.
* Adding translations:
```
{
"Key": "Translation",
}
```

## Translating Strings in HTML Files
* We utilize ejs templating and the i18n function __("Key") to translate strings. Place this wherever text goes and place either the string being translated or the phrase used as the key within the parentheses in string format. Add the key to all locales files (en.js and es.js) along with it's corresponding translation as the value.
```
<%= __("Key") %>
```
## Translating Strings in JavaScript Files
Strings found in javascript files are translated by editing both the js file and the HTML file that renders the .js code. For this, we'll use the example of the "Pick" string displayed in the play planner with planner.js and rendered by premade.html

1. Create a variable in the HTML file where the string being translated is rendered using the <%= __("Key") %> format described above
```
<script>
    const pick = '<%= __("Pick") %>';
<script>
```
2. change the string in the javascript file to the html file's variable name (in this example, the text attribute's value for the label's initialization is changed from the string "Pick" to the variable initialized in premade.html)
```
    var checkButton = new Button({
        ...
        label: new Label({text:pick, size:65, color:"#f8f9fa", outlineColor:dark})
    });
```
* NOTE: Some strings are found in one javascript file but multiple HTML files. The translation variables must be defined in all HTML files that render the string.
## Grabbing Slides & Audio Using i18n
Audio and slides used in StoryCarnival's source code is stored and accessed from designated folders that are named based on the story name. To use multi-language support, we renamed folder's holding the slides and audio based on what it's used for. For the slides, we utilized photo editors such as inkscape and photoshop to make copies of the original english slides with the text translated into Spanish. For the audio, we translated the audio using AWS polly with specific Spanish voices.

### English Audio Voices Settings for AWS Polly
* Narrator:
British-Emma-70% rate

* Bear:
Australian-Nicole-85% rate-+30% pitch

* Cat:
Justin-85% rate-+30% pitch

* Dog:
US-Salli-85% rate-+40% pitch

* Monkey:
Indian-Aditi-85% rate-+30% pitch

* Horse:
Welsh-Geraint-85% rate-+50% pitch

* MiniBird:
US-Ivy-85% rate-+100% pitch

### Spanish Audio Voices Settings for AWS Polly
* Narrator:
US-Penélope-85% rate
amazon:effect vocal-tract-length="+5%"

* Bear:
US-Lupe-85% rate-+30% pitch

* Cat:
US-Penélope-85% rate-+30% pitch

* Dog:
Mexican-Mia-80% rate-+60% pitch
amazon:effect vocal-tract-length="-10%"

* Monkey:
Mexican-Mia-85% rate-+30% pitch

* Horse:
US-Miguel-85% rate-+50% pitch

* MiniBird:
US-Lupe-85% rate-+100% pitch
amazon:effect vocal-tract-length="-15%"


### For Premade Audio/Slides:
1. Audio and slides were stored in folders renamed using either the es/en acronym in between the story's name and whether the folder was for slides or audio (Birthday_Party_en_Images versus Birthday_Party_es_Images)
2. Slides and audio are grabbed in premade.html. First, we redefined the href attribute in home.html where the user picks the story they'd like to play to equal the translation of the query string we'd like the program to render. 
* in home.html:
```
<div class="text-center mt-4"><a class="btn btn-xl btn-primary" id="story1btn" href="<%= __('/playStory?title=Birthday Party') %>"><%= __("StoryButton") %></a></div>
```
* in en.js/es.js:
```
	"/playStory?title=Birthday Party": "/playStory?title=Birthday Party_en",
```
```
	"/playStory?title=Birthday Party": "/playStory?title=Birthday Party_es",
```
3. We defined the 'path' variable to translate to either 'en' or 'es' based on the language chosen by the user. This code turns "/playStory?title=Birthday Party_en" into "Birthday_Party_en" for the 'path' variable's value.
```
 // get URL parameter to find out which story to play
    const queryString = window.location.search;
    const urlParams = new URLSearchParams(queryString);
    let langTitle = urlParams.get('title');
    const path = langTitle.replace(/ /g, '_');
```

4. We then use the musicPath and imgPath variable to define the path that the program grabs the audio & slide folders used to render the story.
```
    musicPath = "/premade_stories/" + path + "_Audio/";
    const imgPath = "/premade_stories/" + path + "_Images/";
```


## What to find in GitHub Documentation
All the i18n specific functions along with their definitions and examples.
Another great repository with great examples and definitions of ways to use i18n: https://github.com/mashpie/i18n-node