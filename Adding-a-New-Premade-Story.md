## First, Prep the Image and Audio Files
1. Create 4 folders in `public\premade_stories`
   - `[Story]_en_Audio` 
      - This folder will hold files named `slide00.mp3`, `slide01.mp3`, etc. containing the English audio for each slide (generated through the AWS console with AWS Polly).
   - `[Story]_es_Audio` 
      - This folder will hold files named `slide00.mp3`, `slide01.mp3`, etc. containing the Spanish audio for each slide (generated through the AWS console with AWS Polly).
      - Leave this folder empty until there is a translation available.
   - `[Story]_en_Images`
      - This folder will hold files named `slide-00.png`, `slide-01.png`, etc. containing the each slide of the English version of the story.
   - `[Story]_es_Images`
      - This folder will hold files named `slide-00.png`, `slide-01.png`, etc. containing the each slide of the Spanish version of the story.
      - Leave this folder empty until there is a translation available.

#### To prep the images manually (see below for more automated option)
1. Download the .ai file or other source file.
2. Open the file in [InkScape](https://inkscape.org/) (a free alternative to Adobe Illustrator).
3. Click `File` --> `Export` --> `Batch export` to export each layer/page as a .png and save to the `[Story]_[en/es]_Images` folder.
4. Rename the files if needed to match the `slide-00.png` naming convention. 
   - In Windows Powershell, there is a batch command that can help with this (make sure to `cd` to the `[Story]_[en/es]_Images` folder first!): `dir | rename-item -NewName {$_.name -replace "_Page ","slide-"}`
   - Make sure that the title slide is labeled as `slide-00`.
   - The `.png` doesn't have to be added to the end of the name, just make sure that the file type is `.png`.
5. Double check the file names -- you may need to append the first 0 for the single-digit slides.
6. If you need to edit the text at all (for example, to translate English to Spanish), you will need to install the [Patrick Hand font](https://fonts.google.com/specimen/Patrick+Hand).
   - It's recommended that you use a different application to edit the text due to issues with Inkscape. [Krita](https://krita.org/en/download/krita-desktop/) works well to edit slide by slide and is free.
   - Make sure to read over every slide to check for spelling mistakes that can come from exporting as well as any notes left in by the artist.

#### Automating Image/PDF Creation

1. Change the story (.ai) file suffix to .pdf -- This is now your PDF
2. Create a directory containing your PDF
3. Add the following script to your directory:

```python3
import pypdfium2 as pdfium

PDF_NAME = ""

story_pdf = pdfium.PdfDocument(PDF_NAME)

for page_number in range(len(story_pdf)):
    page = story_pdf.get_page(page_number)
    image = page.render().to_pil()
    image.save(f"slide-{int(page_number/10)}{page_number%10}.png")
```

4. Install pypdfium2:
```
pip install pypdfium2
```

5. Run the script and upload to github

#### To prep the audio
1. Write out a text file with code for each slide in the story.
   - `myzip.write(generate_audio_file("[Character]","[Text]","slide[##]"))`
   - example: `("MiniBird","Hello.","slide01")`
2. Go to the AWS console and log in
3. Check that your region is `us-east-1`/`US East (N. Virginia)`
4. Search for Lambda

5. Open `generateStoryAudio`
6. Replace the "myzip" lines in the "lambda_handler" function with your new "myzip" lines
7. Change the value in the variable "folder_name" in the function "lambda_handler" to [StoryName]
   - example: `folder_name = "Snow_Day"` / `folder_name = "Snow_Day_short"`

8. Select the dropdown menu for `Test` and click `Configure test event`
9. In the window, select the option `Create New Event` in the "Test event action" option
10. Make the event name `test`
11. Do not change the text in the "Event JSON" text box
12. Hit save and close the pop-up

**Note: Only do steps 8-12 the first time you prep audio**

13. Select the dropdown menu for `Test` and select `test`
14. Click the `Test` button.
15. Click `Deploy`
16. Search "S3"
17. Select the bucket named `premade-story-audio-temp`
18. Search the folders for the name of your story that you created in step 7
19. In this folder there is a zip file with all the audio you generated, download it
20. Unzip the file and save the audio to the proper folder in `public\premade_stories`
21. For any slides without text or are silent including slide00, add a silent audio file. This can be copied from another story.
22. Double check that all of the audio files are in the proper format
   - example: `slide01` \ `slide26`

**Note: If there is a slide with multiple characters talking on one slide you may need to stitch the files together using a program like [Audacity](https://www.audacityteam.org/) so there is only one audio file per slide.**

For Reference, here are the voice settings for each character in English and Spanish.

**English Audio Voices Settings for AWS Polly**

- Narrator: British-Emma
   - `<prosody rate="70%">`
- Bear: Australian-Nicole
   - `<prosody rate="85%" pitch="+30%">`
- Cat: Justin
   - `<prosody rate="85%" pitch="+30%">`
- Dog: US-Salli
   - `<prosody rate="85%" pitch="+40%">` 
- Monkey: Indian-Aditi
   - `<prosody rate="85%" pitch="+30%">` 
- Horse: Welsh-Geraint
   - `<prosody rate="85%" pitch="+50%">` 
- Robot: US-Joey
   - `<prosody rate="85%" pitch="+30%"><amazon:effect vocal-tract-length="-35%">` 
- MiniBird: US-Ivy
   - `<prosody rate="85%" pitch="+100%">` 
- Ma (Monkey's mom): Indian-Raveena
  - `<prosody rate="85%" pitch="+15%"><amazon:effect vocal-tract-length="+10%">`

**Spanish Audio Voices Settings for AWS Polly**

- Narrator: US-Penélope
   - `<prosody rate="85%"><amazon:effect vocal-tract-length="+5%">` 
- Bear: US-Lupe
   - `<prosody rate="85%" pitch="+30%">`  
- Cat: US-Penélope
   - `<prosody rate="85%" pitch="+30%">`  
- Dog: Mexican-Mia
   - `<prosody rate="85%" pitch="+60%"><amazon:effect vocal-tract-length="-10%">` 
- Monkey: Mexican-Mia
   - `<prosody rate="85%" pitch="+30%">`  
- Horse: US-Miguel
   - `<prosody rate="85%" pitch="+50%">`  
- Robot: US-Miguel
   - `<prosody rate="85%" pitch="+30%"><amazon:effect vocal-tract-length="-35%">`  
- MiniBird: US-Lupe
   - `<prosody rate="85%" pitch="+100%"><amazon:effect vocal-tract-length="-15%">`

## Next, Prep the Printable PDFs
1. Combine the pngs into a PDF. This is easy to do if you have Adobe Acrobat Pro, but if not you can use an online tool like [png2pdf](https://png2pdf.com/).
   - Depending on the length of the story, you may have to made multiple PDFs and then combine the PDFs into a single PDF.
2. These PDFs should have all narration written out because the printed stories won't play audio. If there are text changes that need to be made (for example, adding narration), you will need to install the [Patrick Hand font](https://fonts.google.com/specimen/Patrick+Hand) and potentially an editor such as [Krita](https://krita.org/en/download/krita-desktop/).
3. To make the page dimensions fit a printed page easily, print this original pdf to another pdf, specifying letter page dimensions. Save this pdf to the folder `/public/printable_pdfs/[en/es]` following the naming convention `[Story]_Story_Standard.pdf`.
   - Save to the `en` folder for English and `es` folder for Spanish.
   - If you are creating a PDF for the shortened/focused version, title the file `[Story]_Story_Short.pdf`.

## Next, set up the text in the i18n dictionary files
For details on i18n, see the [[wiki page|Multi-Language-Support-Using-i18n]]. **Note: it may be helpful to save a backup of the original & new dictionary files because when you are testing, these dictionary files could be overwritten if they are not formatted properly. It is always good to double check that commas are at the end of rows, etc.**

To the `/dicts/en.js` and `/dicts/es.js` dictionary files you will need to add key-value pairs for:
1. The story preview image (e.g., `"premade_stories/Snow_Images/slide-29.png": "premade_stories/Snow_en_Images/slide-29.png"`)
   - Only do this if you are adding an entirely new story. Short/focused stories and a 2nd part won't need this.
2. The story title (e.g., `"Snow Day": "Snow Day"`)
3. A one-sentence description of the story: (e.g., `"SnowDescript":"Bear, Cat, Monkey, and Dog each have different ways they want to play on a snowy day."`)
   - Also only do this for an entirely new story.
3. The call to play the story with the appropriate title (e.g., `"/playStory?title=Snow":"/playStory?title=Snow_en"`
4. Any role text not already listed in `views/premade.html` (e.g., `"I am the finder. I can find anything the group needs.": "I am the finder. I can find anything the group needs."`)
4. The full text of each Voice Agent speech suggestion -- these should be listed in the Word doc script for each story (e.g., `"What should we do outside first?": "What should we do outside first?"`).
   - If this isn't an entirely new story, check to see if the suggestions for this part/short version are the same as the previous version of this story that was added. Duplicates won't harm anything, but they also aren't necessary.

**Note: if needed, add placeholders for Spanish until translation is finalized. It's fine if these are in English, this just makes it easier for later translation to keep everything straight and won't affect anything for now.**

## Then, update the appropriate html/js files
1. In `views/home.html` add a "Portfolio Item" to display the preview image for the story. If needed, use [ejs](Resources/Intro-to-ejs) to hide this when the site is displayed in languages the story has not yet been translated into. For example:
   ``` 
   <% if (locale == "en") { %>
      <div class="col-md-6 col-lg-4 col-6 mb-5 mb-md-0">
         <div class="portfolio-item mx-auto" data-toggle="modal" data-target="#story6">
             <div class="portfolio-item-caption d-flex align-items-center justify-content-center h-100 w-100">
               <div class="portfolio-item-caption-content text-center text-white"><i class="fas fa-plus fa-3x"></i></div>
             </div><img class="img-fluid" src="<%= __('premade_stories/Snow_Images/slide-29.png') %>" alt="Snow Day Story"/>
         </div>
      </div>
   <% } %> 
   ```
2. Also in home.html, add a "Portfolio Modal" section, updating the title, description, image, and link as needed.
3. In `views/premade.html` and `views/voiceAgent.html` add the voice agent suggestion text for the story. For example:
   ```
   <!-- Snow Day Voice Agent Prompts -->
    <script>
        var expandOptionsSnow = ['<%= __("What should we do outside first?") %>', '<%= __("We should play hockey on the ice! What gear will we need to get?") %>', '<%= __("We should go exploring! Where do we want to go first?") %>', '<%= __("What should we do inside first?") %>', '<%= __("We should draw how the snow day makes us feel! We can draw ourselves playing in the snow, or we can draw ourselves warm in a blanket fort, or we can draw anything we’d like!") %>', '<%= __("We should look at the plants! Do they look like they’re wintertime plants or summertime plants?") %>'];
        var expandRole1OptionsSnow = ['<%= __("Bear, have you shown the others the view?") %>', '<%= __("Bear, we should keep exploring! Where should we go next?") %>', '<%= __("Bear, let’s go explore the forest! What do you think we’ll find?") %>', '<%= __("Bear, let’s go explore the mountain! What would we need to climb to the top?") %>'];
        var expandRole2OptionsSnow = ['<%= __("Monkey, have you shown the others the frozen pond?") %>', '<%= __("Monkey, let’s play hockey! What do we need to play that game?") %>', '<%= __("Monkey, do the others know how to skate? We should teach them, and all of us can skate together!") %>', '<%= __("Monkey, what other outdoor games should we play? Should we make snowmen and snow angels together?") %>'];
        var expandRole3OptionsSnow = ['<%= __("Cat, have you shown the others your paintings?") %>', '<%= __("Cat, let’s draw the others! How should they pose?") %>', '<%= __("Cat, let’s share our paints! Could we draw something together? What would it look like?") %>', '<%= __("Cat, what else could we make? Could we make sculptures out of snow?") %>'];
        var expandRole4OptionsSnow = ['<%= __("Dog, have you shown the others your greenhouse?") %>', '<%= __("Dog, we should make sure everyone has a snack! What vegetables have you grown in the greenhouse?") %>', '<%= __("Dog, have you taken care of your plants? Do they need more sunlight? Fertilizer? Water?") %>', '<%= __("Dog, what could grow outside in this weather? Should we try planting it in the snow?") %>'];
        var replayOptionsSnowNext = ['<%= __("It’s a snow day! We need to figure out how to enjoy our day off!") %>', '<%= __("We need to decide if we want to play inside or outside! If we play outside, we can go ice-skating or exploring; if we play inside, we can paint or garden!") %>', '<%= __("How did we feel playing alone? How would we feel if we played together?") %>', '<%= __("It was lonely doing our own thing! We should get back together and figure out what to do!") %>', '<%= __("We should play together! That way, we can have fun, and we won’t be lonely!") %>'];
        var replayOptionsSnowPrev = []; 
    </script>
   ```
2. Also in premade.html  and voiceAgent.html add any roles you had to add new text for (e.g., `var gardenerRole = '<%= __("I’m the gardener! I like to take care of my plants!") %>';`)
3. In `scripts/storyData.json`, add entries in `storyJSON` and `agentJSON` with relevant information for the story (use the other entries as references).
4. Now you should be able to see the story display, play through it, and see the voice agent suggestions for the story!