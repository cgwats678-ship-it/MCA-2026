[WEEK 1](https://cgwats678-ship-it.github.io/MCA-2026/week-01/) | [WEEK 2](https://cgwats678-ship-it.github.io/MCA-2026/week-02/) | [WEEK 3](https://cgwats678-ship-it.github.io/MCA-2026/week-03/) | [WEEK 4](https://cgwats678-ship-it.github.io/MCA-2026/week-04/) | [WEEK 5](https://cgwats678-ship-it.github.io/MCA-2026/week-05/) | [WEEK 7](https://cgwats678-ship-it.github.io/MCA-2026/week-07/) | [WEEK 8](https://cgwats678-ship-it.github.io/MCA-2026/week-08/) | [WEEK 9](https://cgwats678-ship-it.github.io/MCA-2026/week-09/) | [WEEK 10](https://cgwats678-ship-it.github.io/MCA-2026/week-10/)
# Week 3: Encoding Basics for Notation

## Task 1
Our first task for this week was to export our musescore files to MusicXML and MEI files. I have attached these files below.

[MusicXML File](begged9.musicxml)

[MEI File](beggedmei.mei)

## Task 2
Our second task was to render our MEI file using Verovio in Github. I have attached the rendering [here](https://cgwats678-ship-it.github.io/MCA-2026/verovio.html)

### 3 XML Elements:
Measure: In MusicXML, the "measure" element uses the attribute "number=" to denote the measure number. It is nested inside of a "part" element when in a standard score-partwise file, and it directly contains child elements such as "note," "rest," "attributes," "direction," "backup," and "forward." In contrast, the "measure" element in MEI uses the attribute "n=..." to denote a measure number, and it sits outside the "staff" element inside a "section," so it wraps all the measures for one bar together. It also does not have the notes directly, and instead holds "section" elements.

Clef: In Music XML, the "clef" element is nested inside "attributes" with separate child tags for the clef sign and staff line. In MEI, the "clef" is written attributes on "staffDef." 

Duration: In Music XML, "duration" is a child element of "note" or "rest." It is measured using relative 'ticks' determined by the "divisions" value, and it is separate from the individual note type. In MEI, the element is abbreviated to "dur." It is an attribute placed directly on "note" or "rest" instead of being nested. It is measured using direct fractions of a whole, and it defines both the visual and rhythmic note type. 
