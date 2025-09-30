# Document Revision History
|Version|Date of Update|Description of Changes|
|:---:|:---:|:---:|
|v1.0.0|2025-XX-XX|Initial Document|

# Project Abstract
Currently, students who wish to use lecture recordings for later review suffer from background noise, poor audio quality, or the blending of digressions with core lecture contents. These issues become even more significant for students with language barriers, disabilities, or difficulties keeping up with fast-paced content. In addition, lecturers also face diverse problems when having to deliver online lectures produced from screen recordings. To address these challenges, we present Re:View, a mobile application that takes in raw lecture recordings and lecture slides to refine them into structured, accessible study materials. By combining audio cleanup, accurate transcription, and alignment with lecture slides, our program turns scattered contents into a clear, reusable and comprehensive lecture resource. Re:View also provides refined lecture transcripts along with automatic annotations for those with disabilities. To summarize, Re:View is a seamless review tool that makes learning easier, more efficient, and more inclusive for everyone involved in education, regardless of their role.

# Target Customers
In principle, Re:View is designed for anyone engaged in verbal lectures accompanied by visual slides, but we particularly focus on courses in higher education.

- Students who need to review lectures and its materials but struggle with poor recording quality or uncertainty about which slide the lecturer is addressing.
- Lecturers who need to deliver high-quality online classes produced from screen recordings. Re:View produces a single lecture material where lecturer's audio is synchronized with the lecture slides.

# Competitive Landscape

## Summary
|Feature / Service|Goodnotes & Notability|ClovaNote & Noted|Re:View|
|:---:|:---:|:---:|:---:|
|Support for Visual Materials|O|X|O|
|Synchronization without Human Intervention|X|O|O|
|Lecture Audio Refinement|X|X|O|

We have explored several note-taking helper applications and audio transcription applications. A common limitation among them was their innate real-time processing, which makes their performance highly dependent on the quality of the recorded audio. Re:View, by contrast, refines the audio before processing, ensuring that the final output remains clear and robust against background noise. Furthermore, Re:View filters out irrelevant digressions, helping users stay focused on the main content of the lecture.

## Goodnotes & Notability
- Popular note-taking helper applications.
- These two applications support students to record the lecture audio while they take notes, and automatically synchronize the written/typed note to lecture audio. Students can therefore listen to lecture audio relevant to some specific note they've taken by tapping the desired note.
- Unlike Re:View, these two applications rely on human activity for synchronization and are not capable of synchronizing pre-written texts present in the lecture slide to the lecture audio. Furthermore, these applications do not provide lecture audio refinement.

## ClovaNote & Noted
- Popular audio transcription applications.
- Both Support automated real-time transcription (synchronized with lecture audio) and AI-powered summarization. In addition, Noted also supports in-place note taking while the audio is being transcribed.
- Unlike Re:View, this application is limited to verbal inputs. Students would need to search through the lecture slides in order to find the content the lecturer is referring to.

# Functional Requirements

## Use cases
|Goal|User would like to review a single lecture|
|:---:|:---|
|Actor|Students (Users) in short of time, needing time-efficient review|
|Pre-conditions|The student has a recording file and the slide for the lecture|
|Main Scenario|1. User starts the app|
||2. User taps the add button of the desired category (subject)|
||3. User provides an identifier, audio file (m4a), and a lecture slide file (pdf)|
||4. User waits for the synchronized lecture material to be generated (presumably in background)|
||5. The user taps the lecture and plays the synchronized lecture material in the main screen|
|Extensions|3a. If user did not provide the audio file in m4a format, throw an error message|

|Goal|User wants to group several generated materials by subject|
|:---:|:---:|
|Actor|User who has generated several lectures with the app and need to organize the main screen|
|Pre-conditions|The user is at the main screen|
|Main Scenario|1. |

|Goal|User wants to watch a pre-generated lecture material again right away|
|:---:|:---:|
|Actor|User who have already used the functionality to generate lecture materials|

|Goal|User wants to edit metadata for existing subject or lecture|
|:---:|:---:|

|Goal|User wants to distribute a high-quality lecture|
|:---:|:---:|

# Non-Functional Requirements
|Requirement|Description|
|:---:|:---:|
|End-to-End Latency|No more than 5 minutes|
|Synchronization Accuracy|F1 score higher than 0.90|
|Storage Memory Consumption|Light enough for the user to store at least all the materials for a full semester|
|Target Devices|Mobile phones with Android (Tablets as well, if time permits)|

# User Interface (UI) Requirements