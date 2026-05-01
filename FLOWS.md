Introducing randomness into our process: 

Chance controls
Generate / Transform MIDI
Follow Actions
MIDI effects

Probability in the MIDI Editor

A. Chance Parameter

Each note can have a probability of playing (0–100%)
Location: auxiliary parameters panel per note
Musical application: fixed beginning + variable ending — creates variation without manual duplication
B. Play All / Play One (Live 12)

Play All: group notes together — all play or none play (grouped probability)
Play One: group notes — only one from the group plays each time (random selection)
C. Velocity Randomization

Velocity panel: auxiliary parameters per note
Randomize button: repeatedly press until it sounds good
"I hear intention in it — subjects of sentences and subordinate clauses"
Some things become more important than others
Generate and Transform Tools

A. Generate Functions

Rhythms: library of rhythmic patterns — set steps, density, pattern type
Seeds: random note distributions within a range
Shape: draw a shape, it creates corresponding notes mapped to pitch
Stacks: quick chord generation — set roots, chord types, randomize
Euclidean: maximum even distribution of events across steps
Odd number into even grid = compelling patterns found across cultures
Voices parameter: different drums get different Euclidean rotations
B. Transform Functions

Arpeggiate: breaks chords into patterns (up, down, up-and-down)
Strum: staggers chord notes like a guitar strum
Connect: fills gaps between notes with melodic material
All transforms are live/non-destructive — original material still present
V. Follow Actions

A. What Follow Actions Do

Define what happens when a clip ends (or after a set duration)
Location: Launch panel in clip view (double-click a clip in Session View)
B. Basic Setup

"When this one is done, go to the next one 100% of the time"
Blank row between clips = group boundary
Follow actions stay within their group
C. Linked vs. Unlinked

Linked: action triggers at clip end (each clip can be different length)
Unlinked: action triggers at a set time interval regardless of clip length
Time notation: Bars.Beats.Subdivisions
Example: "0.1.0" = one beat of each clip before jumping
D. Action Types & Probability

Next / Previous: sequential movement
Any: random, can repeat same clip
Other: random, won't repeat current clip
First / Last: jump to boundary of group
Two actions can be set with percentage distribution
Example: 80% play self, 20% play next = "network of possible state changes"
E. Musical Application: Main Loop + Variations

First clip: mostly plays itself, sometimes triggers next
Variation clips: when done, return to first
Result: predictable pattern with random fills
Student Practice #3 (~5 min): Set up a follow action system in Session View. Create a main loop and 2–3 variations. Weight the probabilities so the main loop dominates.

MIDI Effects

A. Set up

New MIDI track with a simple sound
Create a short clip with one repeating note
Everything that follows transforms this single note into a generative stream
B. The Random MIDI Effect

Adds or subtracts a value from the incoming note number
Chance: probability of randomization (50% = half the time)
Choices/Range: how many semitones it can deviate
Direction: both, up only, or down only
Interval multiplier: spreads choices (x1 = chromatic, x3 = minor thirds, x4 = major thirds)
C. The Scale MIDI Effect

Maps all 12 notes onto a chosen scale — forces random output into key
Different scales = different moods (Major vs. Dorian vs. Pentatonic)
Place after Random in the chain
D. Velocity + Gate Technique

Velocity effect #1: random velocity for varied dynamics
Velocity effect #2 (Gate mode): only allows through velocities within a range
Notes below threshold don't play — creates rests
"Operates as a kind of sieve" — rhythmic variation through note filtering
Result: "A lot more musical"
E. Additional MIDI Effects (Quick Survey)

Note Length: set duration (short staccato to long legato)
Pitch: transposer — shift the center of your random field
MIDI Chord: adds parallel notes above (e.g., +4 and +7 = triad)
F. LFO as Meta-Controller

Map LFO to any MIDI effect parameter (note length, pitch, random range)
Random waveform = ever-changing variation
"Abstract shape that's an automatic knob turner"
Connect to what they already know from CURVES: same LFO concept, new application
Packs

A. What Are Packs?

Curated collections of instruments, effects, and devices you can add to Live
Some are free with Suite, others are paid
Found in the browser: Packs section → click the download icon to install
Think of them as "expansion modules" for Ableton
maxforlive.com: thousands of free community-built devices — sequencers, synths, effects, utilities
B. Exploring the Probability Pack

Made by: Sonic Faction, included free with Suite
Install it together: everyone opens Packs in the browser, downloads Probability Pack


[Music as a Process](https://pub.ecc.xyz/PUBLISH/Music+as+(Composition+Course)/Music+as+a+Process)

[Music as a Pattern](https://pub.ecc.xyz/PUBLISH/Music+as+(Composition+Course)/Music+as+a+Pattern)