[WEEK 1](https://cgwats678-ship-it.github.io/MCA-2026/week-01/) | [WEEK 2](https://cgwats678-ship-it.github.io/MCA-2026/week-02/) | [WEEK 3](https://cgwats678-ship-it.github.io/MCA-2026/week-03/) | [WEEK 4](https://cgwats678-ship-it.github.io/MCA-2026/week-04/) | [WEEK 5](https://cgwats678-ship-it.github.io/MCA-2026/week-05/) | [WEEK 7](https://cgwats678-ship-it.github.io/MCA-2026/week-07/) | [WEEK 8](https://cgwats678-ship-it.github.io/MCA-2026/week-08/) | [WEEK 9](https://cgwats678-ship-it.github.io/MCA-2026/week-09/) | [WEEK 10](https://cgwats678-ship-it.github.io/MCA-2026/week-10/)
# Week 5: Standards in Curation

## Task 1
Different pieces of music can provide a variety of metadata, but this is a list of metadata that provides important information about a piece and can apply to many different kinds of pieces:

**Title**: The name of the piece

**Composer**: The person/people that created the work

**Arranger**: The person/people that transcribed the work

**Lyricist**: The person/people that wrote the words

**Publisher**: The person/people that published the work

**Date of Publication**: When the work was published


## Task 2
My modified MEI file can be found [here](beggedmei%20(1).mei)

I had trouble switching to mei-all, so I used mei-basic and copy and pasted links instead of using auth.uri.

## AI Usage
**Date**: 07/12/2026

**Tool**: Google Gemini

**Prompt**: <meiHead>
      <fileDesc>
         <titleStmt>
            <title>begged</title>
            <composer>Olivia Rodrigo</composer>
            <arranger>Caroline Watson</arranger>
            <lyricist>Olivia Rodrigo</lyricist>
            <respStmt>
               <persName role="composer">Composer / arranger</persName>
            </respStmt>
         </titleStmt>
         <pubStmt>
            <date isodate="2026-11-24T14:22:30" />
         </pubStmt>
      </fileDesc>
   </meiHead>
I have to include Title, Composer, Arranger, Lyricist, Publisher, and Date of Publication in an MEI file. How does this code look?

**Result**: Missing the publisher, isodate is the automatic upload date, not the date published, lines 8-10 are placeholders
