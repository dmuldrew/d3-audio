# Origins & Inspiration — `d3-audio`

`d3-audio` grew out of a decade-long exploration into **"audible-izing" real-world datasets**—translating regularly-timed civic, scientific, and algorithmic data into structured musical arrangements that preserve both analytical clarity and emotional resonance.

---

## 🚲 The Origin Story: The Songs of Seattle’s Pronto Bike Stations (2015)

The conceptual roots of `d3-audio` trace back to **2015**, when **Daniel Muldrew** won the **"Most Creative"** award in Seattle’s **Pronto Cycle Share Data Challenge**.

While most hackathon participants focused on the 22 MB trip-log dataset, Muldrew looked at the overlooked **871 MB station status dataset**—minute-by-minute counts of bikes docked at stations across Seattle—and asked: *what if you turned regularly-timed bike counts into music?*

Each resulting composition represented a full 24-hour day starting at midnight, highlighting distinct civic rhythms on days such as **Bike to Work Day**, **Martin Luther King Jr. Day**, and **April Fools’ Day**.

### Musical Design & Minimalist Influence (*"In C"*)
Inspired by **Terry Riley’s minimalist classic *"In C"***—which opens with a repeating middle C pulse before layering independent melodic figures—Muldrew designed an ensemble approach for 7 high-activity downtown Seattle stations:

1. **Midnight Baseline Normalization**: Every station’s bike count at midnight was normalized to **middle C (C4)**, so every piece began with all instruments playing in unison.
2. **Consistent Categorical Timbres**: Each of the 7 stations was assigned a distinct instrument sound that remained consistent across different days, allowing listeners to recognize individual stations by timbre.
3. **Harmonic Center Drift**: As bikes were checked out and docked throughout the day, each station’s note moved up and down a musical scale relative to its midnight baseline. Rather than playing isolated single-series melodies, the stations interacted simultaneously—causing the harmonic center of the piece to warp and shift organically as the city moved.

### Design Philosophy: *"Setting Up Your Players for Success"*
In a 2016 interview about the project, Muldrew shared a conversation with a **University of Washington emeritus composer** attending a rehearsal of the **Kronos Quartet**:

> *"When I compose music it’s like writing a play. The best you can do is set up your players for success. The performer will make it their own within your framework."*

That insight became a guiding philosophy for `d3-audio`. Real-world data is messy and unpredictable; you rarely know in advance what shape it will take. Effective data sonification requires designing a **resilient musical framework**—clear baselines, appropriate scales, distinct timbres, and harmonic constraints—so that regardless of what the data does, it remains intelligible and musically compelling.

### Contrast with Contemporary Prior Art
In the interview, Muldrew also discussed **Thomas Levine’s** pioneering data-to-music projects (such as *FMS Symphony* and transit ridership pieces for Chicago buses and New York subways), noting how the Pronto project differed by emphasizing **simultaneous harmonic relationships** among peer stations rather than combining disparate data types or playing notes sequentially.

---

## 🔗 From 2015 Prototype to `d3-audio`

The core ideas tested in the 2015 Pronto Bike Share project directly shaped the architecture of `d3-audio`:

| 2015 Pronto Bike Stations Concept | `d3-audio` Primitive |
|---|---|
| Normalizing midnight bike counts to middle C & stepping along a scale | [`scalePitch()`](README.md#scalepitch) with `.domain()`, `.root()`, and `.quantize(true)` |
| Assigning each of the 7 stations a consistent instrument voice | Multi-track [`Timeline` & `Track`](README.md#-timeline--multi-track-conductor) + categorical timbres / [`scaleSample()`](README.md#scalesample) |
| Simultaneous stations warping the harmonic center over time | [`scaleChord()`](README.md#scalechord) & [`scaleTension()`](README.md#scaletension) |
| Designing a resilient framework for messy, real-world datasets | Composable D3-style audio scalers, equal-loudness normalization, and [`audioLegend()`](README.md#-interactive-audio-legend-audiolegend) |

---

## 📚 Original Source & Citation

This history and the design principles above are documented in the following 2016 interview (cross-posted with **Open Seattle**):

> **Boyd, Katherine.** *"Using Data to Make Music: The Songs of Seattle’s Pronto Bike Stations."* **Halcyon Northwest**, March 22, 2016.  
> Archived via the Wayback Machine: [https://web.archive.org/web/20191212053235/http://halcyonnw.com/pronto-bikes-music/](https://web.archive.org/web/20191212053235/http://halcyonnw.com/pronto-bikes-music/)

### Related Media & References
* **YouTube Playlist (Pronto Bike Station Songs)**: [Watch & Listen on YouTube](https://www.youtube.com/playlist?list=PLnYZZJQzKeFDjsYDZztOTM-_jTL7hJkGs)
* **Project Write-Up**: *Music of Pronto Station Status*, by Dan Muldrew ([Archived Google Drive Link](https://web.archive.org/web/20191212053235/https://drive.google.com/file/d/0Bz7DCEp8WYW0bURhaThBT3ZMVHM/view))
* **Press Coverage**: *Hacking Seattle’s Bike Share, Part 2: A day of Pronto in song*, Seattle Bike Blog, Dec 2, 2015 ([Archived Article](https://web.archive.org/web/20191212053235/http://www.seattlebikeblog.com/2015/12/02/hacking-seattles-bike-share-part-2-a-day-of-pronto-in-song/))
* **Musical Inspiration**: Terry Riley, *"In C"* (1964) ([YouTube Reference](https://www.youtube.com/watch?v=yNi0bukYRnA))
* **Prior Art Mentioned**: Thomas Levine — [*FMS Symphony*](https://web.archive.org/web/20191212053235/https://thomaslevine.com/!/fms-symphony/) & [*Ridership Rachenitsa*](https://web.archive.org/web/20191212053235/https://thomaslevine.com/!/ridership-rachenitsa/)

---

[← Back to Documentation (`README.md`)](README.md)
