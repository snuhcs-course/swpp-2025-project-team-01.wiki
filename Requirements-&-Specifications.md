# 1. Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-10-02|Initial Document|
|v1.1.0|2025-10-19|Update User Stories & UI wireframe|
|v1.2.0|2025-11-02|Update Use Cases|
|v1.2.1|2025-11-02|Choose User Stories for UAT|
|v1.3.0|2025-11-15|Update User Stories for multilingual support|
|v1.3.1|2025-11-16|Update Figma diagrams|
|v1.3.3|2025-11-30|Update Figma diagrams|
|v1.3.4|2025-12-04|Minor updates on Competitive Landscape|
|v1.4.0|2025-12-05|Update Project Abstract, Target Customers, Functional Requirements, and Figma diagrams|
|v1.4.1|2025-12-07|Update Target Customers & Competitive Landscape| 

# 2. Project Abstract
Currently, students who wish to use lecture recordings for later review suffer from background noise, poor audio quality, or the blending of digressions with core lecture contents. These issues become even more significant for students with language barriers, disabilities, or difficulties keeping up with fast-paced content. To address these challenges, we present Re:View, a mobile application that takes in raw lecture recordings and lecture slides to refine them into structured, accessible study materials. By combining audio cleanup, accurate transcription, and alignment with lecture slides, our program turns scattered contents into a clear, reusable and comprehensive lecture resource presented in a video-like format. Re:View also provides refined lecture transcripts along with automatic annotations for those with disabilities. To summarize, Re:View is a seamless review tool that makes learning easier, more efficient, and more inclusive for every student.

# 3. Target Customers
In principle, Re:View is designed for anyone who takes verbal lectures accompanied by visual slides, but we particularly focus on courses in higher education.

- Students who need to review lectures and its materials but struggle with poor recording quality or uncertainty about which slide the lecturer is addressing.
- Students who have difficulties with foreign language(English/Korean) so want to watch the lecture with translated subtitles and transcripts.
- Students who want to study lecture materials at a customized pace to compensate for the instructor's incompatible speaking rate or unclear pronunciation
- Learners with hearing impairment who seek lectures with time-synced captions that align accurately with the course slides.

# 4. Competitive Landscape

## 4.1. Summary
|Feature / Service|Notability|Goodnotes|ClovaNote & Noted|Re:View|
|:---:|:---:|:---:|:---:|:---:|
|Visual Material Support|O|O|X|O|
|Cross-Platform Support|X|O|O|O|
|Transcript-Audio Synchronization|X|X|O|O|
|Lecture Audio Reconstruction (TTS)|X|X|X|O|
|Slide-Audio Synchronization|X|X|X|O|

We have explored several note-taking helper applications and audio transcription applications. A common limitation among them was the lack of synchronization between audio and slides, keeping the tools at bay from creating a structured, refined study materials. Also, none of the current tools provide integrated TTS generation functionality - leaving it to users to try to understand with poor audio quality.

## 4.2. Goodnotes & Notability
- Popular note-taking helper applications.
- These two applications support students to record the lecture audio while they take notes, and automatically synchronize the written/typed note to lecture audio. Students can therefore listen to lecture audio relevant to some specific note they've taken by tapping the desired note.
- Notability lacks support for non-iOS platforms.
- Unlike Re:View, these two applications rely on human activity for synchronization and are not capable of synchronizing pre-written texts present in the lecture slide to the lecture audio. Furthermore, these applications do not provide lecture audio refinement.

## 4.3. ClovaNote & Noted
- Popular audio transcription applications.
- Both Support automated real-time transcription (synchronized with lecture audio) and AI-powered summarization. In addition, Noted also supports in-place note taking while the audio is being transcribed.
- Unlike Re:View, this application is limited to verbal inputs. Students would need to search through the lecture slides in order to find the content the lecturer is referring to.

# 5. Functional Requirements

## 5.1. Use Cases
|Goal|User would like to review a single lecture|
|:---:|:---|
|Actor|All users of Re:View who would like to create new lecture|
|Pre-conditions|User has a recording file and the slide for the lecture|
|Main Scenario|1. User starts the app|
||2. User taps the menu button to open the menu bar.|
||3. User taps 'create lecture' button.|
||4. User provides the identifiers (subject, week, name), lecture's language, a lecture slide file (pdf), and one or more audio files (m4a)|
||5. User waits for the synchronized lecture material to be generated (presumably in background)|
||6. User taps the lecture in the main screen and plays the synchronized lecture material|
|Extensions|2a. User can also open lecture creating screen by tapping plus button at the home screen|
||3a. If user did not provide the audio file in m4a format, throw an error message|
||4a. User may not select the subject for the lecture, then it is classified to uncategorized lectures|
||5a. The progress widget informs the user of the creation progress|
||5b. Sliding the widget upwards let it collapse|
||5c. App sends notification when finished generating the material|
||6a. Default view is vertical; user can tap the expand button bottom right in the player section, and rotate the phone to view the lecture horizontally|
||6b. User can see the synchronized transcript & slides progressing sentence by sentence|
||6c. User can select to view the transcript in either Korean or English using the blue button at the top of the transcript window|
||6d. User can adjust the playback speed using the button in the top-right corner|
||6e. User can choose between the original voice and the TTS (Text-to-Speech) using the TTS button|
||6f. User can toggle auto slide matching feature on or off by using the top rightmost button|
||6g. User can tap a specific slide or sentence to jump directly to that point in the lecture|

|Goal|User would like to view the lecture horizontally (tablet)|
|:---:|:---|
|Actor|Users who prefer horizontal view with larger video|
|Pre-conditions|User is at the main screen with the desired lecture material already generated by the app|
|Main Scenario|1. User taps the desired lecture|
||2. User rotates the phone to a horizontal orientation|
||3. Everything disappears from the screen except the lecture|
||4. User can tap the screen to view the play/pause button, the 15 secs skip buttons, the play bar, and utility buttons|
|Extensions|4a. User can tap the bottom right transcript button to view the lecture transcript|
||4b. User can select to view the transcript in either Korean or English using the button at the top of the transcript window|
||4c. User can toggle the subtitles (lecture transcript, sentence by sentence) on or off|
||4d. User can swipe up from the bottom to open the lecture slide bar, then tap a slide to jump to that point in the lecture|
||4e. User can skip 15 seconds forward or backward using buttons placed on either side of the play/pause button|
||4f. User can adjust the playback speed using the button in the top-right corner|
||4g. User can choose between the original voice and the TTS (Text-to-Speech) using the TTS button|
||4h. User can toggle auto slide matching feature on or off by using the top rightmost button|

|Goal|User wants to view the subjects that is annotated with specific tags|
|:---:|:---|
|Actor|User who needs to view only the lectures that have the desired tags to focus on the most relevant content|
|Pre-conditions|User is at the main screen and already has several subjects with different tags|
|Main Scenario|1. User taps the filter button to view the list of existing tags|
||2. User taps on the first tag he/she desires, and only the subjects having that tag remains on the main screen|
||3. User can enable multiple tags to view the categories with all of the enabled tags|
|Extensions|2a. The default state of the opened filter tab is all tags disabled, where all subjects are visible|
||3a. User can toggle the tag buttons: tapping an enabled tag again will disable it|
||3b. If there is only one tag turned on and the user taps at the tag, main screen returns to the default state (2a)|
||3c. If user tap the filter button with multiple tags enabled, all tags are released|

|Goal|User wants to view the subjects that is set favorite|
|:---:|:---|
|Actor|User who needs to view only the lectures whose subject has been set favorite|
|Pre-conditions|User is at the main screen and already has several favorite subjects (starred)|
|Main Scenario|1. User taps the favorite button (star)|
||2. User can view only favorite (starred) subjects|
|Extensions|2a. User can clear favorite button to view all the subjects|

|Goal|User wants to edit tags|
|:---:|:---|
|Actor|User who wants to add/delete/add tags|
|Pre-conditions|User is at the main screen|
|Main Scenario|1. User taps the menu button to open the menu bar|
||2. User taps 'edit tags' menu to enter tags editing screen|
||3. User can select tag color theme with radio buttons|
||4. User can choose the tag to be edited, and can edit the name|
||5. User can delete the chosen tag using tag deleting button|
||6. User can add tags using plus button, and can modify the name as done in 4.|
|Extensions|4a. If user leave the screen without tapping the apply button, the name modification is not be applied|
||4b. If there isn't any tag, the bottom buttons don't work|

|Goal|User wants to edit the existing subjects|
|:---:|:---|
|Actor|User who wants to add/delete/edit subjects|
|Pre-conditions|The user is at the main screen|
|Main Scenario|1. User taps the edit button (pencil) to enter editing mode|
||2. User can modify the order of lectures in the subject by drag-and-drop|
||3. User can modify the order of subjects by drag-and-drop|
||4. User can edit/delete the subject by tapping pencil button of subject header|
||5. User can add subjects by tapping the top rightmost plus button|
|Extensions|4a. In the editing dialog, user can modify the name of the subject|
||4b. In the editing dialog, user can modify the tags of the subject|
||4c. In the editing dialog, user can delete the subject by tapping subject deleting button|
||5a. User should enter the name of the subjects|
||5b. User may select tags for the subject|
||5c. User can add tags in subject adding dialog|


|Goal|User wants to edit the existing lectures|
|:---:|:---|
|Actor|User who wants to edit/delete lectures|
|Pre-conditions|The user is at the main screen|
|Main Scenario|1. User long-presses the lecture to be edited/deleted|
||2. User can modify the name/week of the lecture in the dialog|
||3. User can change the subject of the lecture with the drop-down in the dialog|
||4. User can delete the lecture by tapping lecture deleting button|
|Extensions|1a. User can also get into the editing dialog by tapping pencil button beside the lecture title in editing mode|

|Goal|User wants to modify the existing settings|
|:---:|:---|
|Actor|User who wants to modify display mode/TTS/accessibility/language settings|
|Pre-conditions|The user is at the main screen|
|Main Scenario|1. User taps the menu button to open the menu bar|
||2. User taps 'settings' menu to enter settings mode|
||3. User taps 'display mode'/'TTS'/'accessibility'/'language' to enter each modes|
|Extensions|3a. User can change display mode (light/dark/system setting) in display mode screen|
||3b. User can change the gender of TTS in TTS screen|
||3c. User can toggle high contrast/reduce actions/highlighting subtitle on or off in accessibility screen|
||3d. User can modify the language of the app (Korean/English) in language screen|

|Goal|User wants to see help on how to use the app|
|:---:|:---|
|Actor|User who wants to see help on how to use the app|
|Pre-conditions|The user is at the main screen|
|Main Scenario|1. User taps the menu button to open the menu bar|
||2. User taps 'settings' menu to enter settings mode|
||3. User taps 'Help' to enter Help mode|
||4. User can see help on how to use the app|

## 5.2. User Stories

### 5.2.1. Lecture Generation

**Generation from a single recording and a slide PDF file**

- User Story
  - As a student user, I can generate a synchronized lecture material from my recording and slides, so that I can review the lecture.

- User Acceptance Criteria
  - Given: The user provides a slide PDF file and one or multiple lecture recording(s) corresponding to the slide PDF file.
  - When: The user confirms the provided files and identifiers for the lecture.
  - Then: Synchronized lecture material should be generated in background and the user should be notified that the generation process has been finished.

**Generation from multiple recordings and a slide PDF file**

- User Story
  - My professor spent two classes on the given lecture slide PDF file. As a student user, I can generate an integrated lecture encompassing all contents of the PDF file, so that I can review the whole slide PDF file without being interrupted.

- User Acceptance Criteria
  - Given: The user provides multiple recordings (with specified slide range for each recording) and a slide PDF file.
  - When: The user adds the files and confirms the files and identifiers for the lecture.
  - Then: The generated lecture transcript must contain all given recordings, and be correctly aligned to the whole PDF file.

**Generation from a single recording that covers only a portion of the slide PDF**

- User Story
  - My professor did not finish the given lecture slide PDF file in today's class, and I know the range of slides that he/she covered. As a student user, I can generate a synchronized lecture material where the audio is aligned to the corresponding part of the slides, so that I can review today's lecture before next class which will cover the remaining slides.

- User Acceptance Criteria
  - Given: The user provides a slide PDF file, and a lecture recording that covers only a portion of the slide PDF file.
  - When: The user adds the files and confirms the files and identifiers for the lecture.
  - Then: The generated lecture transcript should be aligned to the slides of given range. For English lectures, TTS audio is also generated and aligned.

**Supporting multilingual lectures (English and Korean)**

- User Story
  - As a student attending both English and Korean lectures, I want to process lecture recordings in both languages with accurate transcription and translation, so that I can review lectures regardless of the language they were delivered in.

- User Acceptance Criteria (English lectures)
  - Given: The user provides an English lecture recording and PDF slides, and selects language as English.
  - When: The user confirms the files and starts generation.
  - Then: The system generates English transcript (original), Korean translation, slide alignment, and TTS audio in English.

- User Acceptance Criteria (Korean lectures)
  - Given: The user provides a Korean lecture recording and PDF slides, and selects language as Korean.
  - When: The user confirms the files and starts generation.
  - Then: The system generates Korean transcript (original), English translation, and slide alignment. TTS audio is not generated, and the original audio is used for playback.

**Shortcut from home screen**

- User Story
  - As a user at the home screen, I want a quick shortcut on the Home screen to start creating a new lecture, so that I can generate lectures without navigating through the menu.

- User Acceptance Criteria
  - Given: The user is at the home screen, and the add pill menu is open.
  - When: The user taps on 'Add Lecture' of the add pill menu.
  - Then: The screen is navigated to the lecture form screen.

### 5.2.2. Lecture Playback

**Vertical playback (default)**

- User Story
  - As a user who has difficulties with verbal understanding, I want to view the lecture in a vertical layout with a synchronized transcript scrolling alongside the audio, so that I can better follow and review the lecture.
  - As a user who values privacy, I want to view the lecture in a vertical layout, so that people are unable to recognize that I am studying.

- User Acceptance Criteria
  - Given: The user has already generated the synchronized lecture material, and has not removed the audio & PDF files.
  - When: The user taps the desired lecture at the main screen.
  - Then: The lecture is played vertically with the synchronized transcript located below, and the transcript flows together with the lecture audio.

**Horizontal playback**

- User Story
  - As a user who has difficulties reading small text, I want to view the lecture in a horizontal layout with a larger lecture section, so that I can better read the texts in the slides and follow the lecture.

- User Acceptance Criteria
  - Given: The user has already generated the synchronized lecture material.
  - When: The user taps the button corresponding to the desired lecture at the main screen, tap the bottom right expand buttom under the play bar, and rotates the phone to a horizontal orientation.
  - Then: The lecture is played horizontally.

**Synchronous seeking**

- User Story
  - As a user who only wants to review some specific part of the lecture, I want to seek to a specific part of the lecture, so that I can save my time trying to find where the wanted part is.

- User Acceptance Criteria (slide-wise seek)
  - Given: The slide roll is visible to the user.
  - When: The user taps at an arbitrary slide that he or she wants to seek to.
  - Then: The lecture is played synchronously from the first sentence that matched to the selected slide.

- User Acceptance Criteria (sentence-wise seek)
  - Given: The transcript is visible to the user.
  - When: The user taps at an arbitrary sentence that he or she wants to seek to.
  - Then: The lecture is played synchronously from the selected sentence.

- User Acceptance Criteria (time-wise seek)
  - Given: The lecture is being played.
  - When: The user double-taps at right half (forward) or left half (backward) of the screen.
  - Then: The lecture is played at 10 seconds ahead or behind (depending on the desired direction) without breaking the sync.

**Changing transcript language**

- User Story
  - As a user who wants to view the lecture transcript in a different language, I want to toggle between English and Korean transcripts, so that I can better understand the lecture content.

- User Acceptance Criteria (English lectures)
  - Given: The user is playing an English lecture with the English transcript displayed.
  - When: The user taps the language toggle button (ENG → KOR).
  - Then: The transcript is changed to show the Korean translation.

- User Acceptance Criteria (Korean lectures)
  - Given: The user is playing a Korean lecture with the Korean transcript displayed.
  - When: The user taps the language toggle button (KOR → ENG).
  - Then: The transcript is changed to show the English translation.

**Bilingual subtitles**

- User Story
  - As a user watching lectures in horizontal view, I want to toggle subtitle language between English and Korean, so that I can better follow the lecture content.

- User Acceptance Criteria (English lectures)
  - Given: The user is playing an English lecture in horizontal view with English subtitle/transcript turned on.
  - When: The user taps the language toggle button (ENG → KOR) at the top of the transcript part.
  - Then: The subtitles are changed to show the Korean translation.

- User Acceptance Criteria (Korean lectures)
  - Given: The user is playing a Korean lecture in horizontal view with Korean subtitle/transcript turned on.
  - When: The user taps the language toggle button (KOR → ENG) at the top of the transcript part.
  - Then: The subtitles are changed to show the English translation.

**Changing between TTS/original audio (English lectures only)**

- User Story
  - As a user reviewing an English lecture, I want to switch between the clean TTS audio and the original recording, so that I can clarify unclear transcriptions or hear the lecturer's original voice when needed.

- User Acceptance Criteria
  - Given: The user is playing an English lecture with the TTS audio.
  - When: The user taps the audio source toggle button.
  - Then: The lecture playback switches to the original audio while maintaining the current position.

- User Acceptance Criteria (returning to TTS)
  - Given: The user is playing an English lecture with the original audio.
  - When: The user taps the audio source toggle button again.
  - Then: The lecture playback switches back to the TTS audio while maintaining the current position.

**Note:** Korean lectures only support original audio playback, as TTS is not generated for Korean lectures.

**Changing the play speed**

- User Story
  - As a user, I want to take the lecture with higher speed.

- User Acceptance Criteria
  - Given: The user is playing the lecture.
  - When: The user taps the lecture speed button in the play bar state, and select the prefered speed.
  - Then: The lecture is played with that modified speed.

### 5.2.3. Organizing the Lectures

**Subject annotation**

- User Story
  - As a user, I want the lecture to be generated to fall under some subject, so that I can effortlessly study on a specific subject.

- User Acceptance Criteria
  - Given: The user is currently generating a lecture material.
  - When: The user is at the lecture generation screen, and specifies the desired subject.
  - Then: The generated lecture material should appear in the section designated for the specified subject in the main screen.

**Category (Subject) assignment to an uncategorized lecture**

- User Story
  - As a user, I want to give a category to the lectures that I forgot to designate a category when creating, so that I can better organize my home screen.

- User Acceptance Criteria
  - Given: The user has some lectures in 'uncategorized' section.
  - When: The user tap-and-holds at a lecture that he/she wants to give a category, and picks the desired subject.
  - Then: The categorized lecture appears at the subject, grouped together with other lectures of the same subject.

**Viewing subjects by tags**

- User Story
  - As a user, I want to view the subjects that are annotated as this semester's course, so that I do not get distracted by old irrelevant materials.

- User Acceptance Criteria
  - Given: The user has already annotated the subjects with various tags.
  - When: The user opens the filter tab, and taps at the desired tags.
  - Then: Only the subjects with all of the specified tags remain on the main screen.

**Viewing subjects by favorites**

- User Story
  - As a user, I want to utilize favorites, so that I can specify essential subjects.

- User Acceptance Criteria
  - Given: The user has some subjects marked as favorites.
  - When: The user taps at 'favorites' button located next to the 'filter' button.
  - Then: Only the subjects marked as favorites should remain on the main screen.

**Searching lectures**

- User Story
  - As a user who cannot find my desired lecture, I want to get some help finding my lecture, so that I can start watching my lecture.

- User Acceptance Criteria (search by title)
  - Given: The user set the drop-down lecture title in search screen.
  - When: The user taps types the title.
  - Then: The desired lecture appears, and is ready for playing.

- User Acceptance Criteria (search by subject)
  - Given: The user set the drop-down subject in search screen.
  - When: The user types the subject.
  - Then: The lectures within searched subject appears, and the user can find the desired lecture.

- User Acceptance Criteria (search by filter)
  - Given: The user is at the home screen.
  - When: The user opens the filter tab and selects relevant tags.
  - Then: Only the subjects containing all of the selected tags remain on the main screen, including the one that contains the user's desired lecture.

**Editing lectures**

- User Story
  - As a user, I want to edit the identifier of the lecture.

- User Acceptance Criteria
  - Given: The user has the lecture to be edited, and is at the home screen.
  - When: The user long-presses the lecture, and edit the name/week or subject.
  - Then: The lecture's name/week should be modified, and the lecture should appear in changed subject.

- User Acceptance Criteria (Edit Mode)
  - Given: The user has the lecture to be edited, and is at the home screen.
  - When: The user taps the edit mode pill, and then taps at edit icon dedicated to the desired lecture.
  - Then: The dialog to edit lecture identifiers should appear.

**Deleting lectures**

- User Story
  - As a user, I want to delete the lecture.

- User Acceptance Criteria
  - Given: The user is at the home screen.
  - When: The user long-presses the lecture, and tap the delete button.
  - Then: The lecture should be deleted.

- User Acceptance Criteria (Edit Mode)
  - Given: The user has the lecture to be deleted, and is at the home screen.
  - When: The user taps the edit mode pill, and then taps at edit icon dedicated to the desired lecture.
  - Then: The dialog to edit lecture identifiers that include delete button should appear.

**Editing subjects**

- User Story
  - As a user, I want to edit the names of the subjects/the order of the subjects/the order of the lectures in the subject.

- User Acceptance Criteria
  - Given: The user has the subject to be edited, and is at the home screen.
  - When: The user enters edit mode by tapping the edit mode pill, reorders lectures/subjects by drag-and-drop, and edit name/tags in dialog (by tapping the pencil icon at that subject's header).
  - Then: The subjects' name/tags/order and the order of lectures in the subject should be modified.

**Creating subjects**

- User Story
  - As a user, I want to create a subject.

- User Acceptance Criteria
  - Given: The user wants to create a new subject, and is at the home screen.
  - When: The user taps the top-right plus button, and enter appropriate name/tags.
  - Then: The new subject should be created.

**Deleting subjects**

- User Story
  - As a user, I want to delete the lecture.

- User Acceptance Criteria
  - Given: The user wants to create a new subject, and is at the home screen.
  - When: The user enters edit mode by tapping the edit mode pill, taps the edit icon at that subject's header.
  - Then: The subject edit dialog including delete button should appear.

**Editing tags**

- User Story
  - As a user, I want to edit the color theme and the name of a tag.

- User Acceptance Criteria
  - Given: The user has the color theme/tag to be edited, and at the tags edit screen.
  - When: The user taps a new color theme, select the tag, and edit the name.
  - Then: The tag color theme should be changed, and the name of the tag should be modified.

**Deleting tags**

- User Story
  - As a user, I want to delete the tag.

- User Acceptance Criteria
  - Given: The user has the tag to be deleted, and at the tags edit screen.
  - When: The user select the tag, and taps the tag deleting button.
  - Then: The tag should be deleted.

**Creating tags**

- User Story
  - As a user, I want to create a new tag.

- User Acceptance Criteria
  - Given: The user wants to create a new tag, and at the tags edit screen.
  - When: The user taps plus button beside the existing tags, and enter the name.
  - Then: The new tag should be made.

### 5.2.4. Accessibility Features

**High-contrast mode**

- User Story
  - As a user with bad eyesight, I want the contents to be high-contrasted with respect to the background, so that the contents are more clearly visible.

- User Acceptance Criteria
  - Given: The user is at the accessibility features screen of settings section.
  - When: The user enables high contrast mode by tapping at the switch.
  - Then: All contents of the app (including lecture slides) becomes high-contrasted.

**Diminish animation & motion effects**

- User Story
  - As a user who is sensitive to motion or prefers faster transitions, I want to diminish visual effects, so that I can navigate the app without distracting, excessive, or uncomfortable motion effects.

- User Acceptance Criteria
  - Given: The user is at the accessibility features screen of settings section.
  - When: The user enables reduced motion mode by tapping at the switch.
  - Then: Screen transitions become faster as transition animations are disabled.

**Emphasize subtitles**

- User Story
  - As a user who has highly nearsighted, I want the subtitles to be in larger & bolder font, so that I can read the subtitles better.

- User Acceptance Criteria
  - Given: The user is at the accessibility features screen of settings section.
  - When: The user enables emphasized subtitles, and then plays a lecture with subtitles enabled.
  - Then: The subtitles are enhanced in readability due to changes in the size and boldness of the font.

### 5.2.5. Settings

**Display mode**

- User Story
  - As a user with bad eye health, I want to use the application in dark mode, so that I can maintain my eye health.
  - As a user studying with bright lights, I want to use the application in light mode, so that I can better read the screen.

- User Acceptance Criteria
  - Given: The user is at the settings screen.
  - When: The user taps the display mode button, and chooses the preferred display mode.
  - Then: The app’s colors should adapt to the selected display mode.

**Language**

- User Story
  - As a user with English/Korean as my mother tongue, I want to use the application in English/Korean, so that I can better understand the interface.

- User Acceptance Criteria
  - Given: The user is at the settings screen.
  - When: The user taps the languages button, and chooses the preferred language.
  - Then: The app’s interface should adapt to the selected language.

**TTS configurations (Applies to English lectures only)**

- User Story
  - As a user processing English lecture recordings, I want to choose the TTS voice gender, so that the generated audio is more pleasant and suitable for my preference.

- User Acceptance Criteria
  - Given: The user is at the settings screen.
  - When: The user taps the TTS gender button, and chooses the preferred gender.
  - Then: From now on, newly generated English lecture materials will use the selected TTS voice. This setting does not apply retroactively to existing lectures.

**Note:** TTS is only generated for English lectures. Korean lectures use the original audio and are not affected by this setting.

**Help**

- User Story
  - As a user who is confused or forgot about how to use the app, I want to learn how to utilize the application, so that I can better use the application.

- User Acceptance Criteria
  - Given: The user is at the settings screen.
  - When: The user taps the help button.
  - Then: The screen should display the help document in the set language.

## 5.3. User Acceptance Test (UAT)
We will use 6 following user stories for the user acceptance test:

- **Lecture Generation**
- **Synchronized seeking**
- **Bilingual subtitles**
- **Searching lectures**
- **Changing between TTS/original audio**
- **High-contrast mode**

# 6. Non-Functional Requirements
|Requirement|Description|
|:---:|:---:|
|End-to-End Latency|No more than 5 minutes|
|Synchronization Accuracy|F1 score higher than 0.80|
|Storage Memory Consumption|Light enough for the user to store at least all the materials for a full semester|
|Target Devices|Mobile phones with Android (Tablets as well, if time permits)|

# 7. User Interface (UI) Requirements
<img width="7362" alt="Figma_final" src="https://github.com/user-attachments/assets/e5642797-29f3-483f-9d56-661178ac1015" />

