Sept 17 
- [ ] ordered daisy 
- [ ] 

Sept 13 - prep for class 1
- [ ] considering options for design projects
- [ ] daisy based?
- [ ] daisy boards with control inputs currently sold out
- [ ] daisy control boxes not on sale at present
- [ ] considering using leap controller as built into controller box for noisy hand waving theremin type device
- [ ] considering design something like a K-devices plug in gen to port to ableton move and use as live effects/creation box
- [ ] considering using an ordered sonorous objects electromagnetic mic (or use electrosuch with wireless) as input for looper, sound generator box
- [ ] thinking a lot about controller devices

Sept 20
- [ ] bought $10 karaoke mic as possible daisy hack box
- [ ] started reading Jeff Kaiser and Gregory Taylor’s building max loopers  book
- [ ] interested in saturation/feedback loops within looper

Sept 22
- [ ] trying to figure out RNBO and Move 


Sept 26
- [ ] Karooke mic was pulled apart, all switches on circuit board so of no real use
- [ ] 


Sept 27
- [ ] checking ada fruit for interface ideas
- [ ] ipod scroller https://www.adafruit.com/product/6310
- [ ] capacitive https://www.adafruit.com/product/6310
- [ ] rotary controllers https://www.adafruit.com/product/5752#description
- [ ] tactile switches for karaoke rebuild? https://www.adafruit.com/product/5493
- [ ] joystick switch? https://www.adafruit.com/product/480
- [ ] 808 type switch board https://www.adafruit.com/product/5631
- [ ] grid switch board https://www.adafruit.com/product/5157
- [ ] 
Sept 30
- [ ] json editor https://jsoneditoronline.org/#left=local.kasabe&right=local.kuvuqe

Oct 6 
- [ ] new plan - build prototype looper on Move in RNBO. If its good, buy a daisy board with similar knobs/buttons
- [ ] exported looper on Move through RNBO, have basic access to parameters.
- [ ] Next plan is to make use the move template to assign pads to transport buttons
- [ ] working on adding saturation and gate

**Oct distractions**
Dracula at the Grand Theatre - 300 cues, music and sound design, full on wireless, big show - opened
GoodNight Desdemona @ Canstage - 100 or so cues, music and sound design, fairly big show - opened
King James Bible @ NAC - remount but 4 days of 12 hour days to get it opened
Treemonisha @ Centennial Theatre in Winnipeg - sound design, minimal gig but in the theatre long days

Nov 6
- [ ] learning control of led’s and controllers on Move
- [ ] Can access param on knob controllers on Move but can’t yet assign record/play/stop to pads
- [ ] can access led’s on pads 
- [ ] working with simple noise with filter to try to test controller assign
- [ ] working with basic synth to get Move pads to work as keys
- [ ] considering routing for adding tanh and freq shifter inside loopers
- [ ] still trying to get one looper set up to work with line of pads and assignable controllers per looper, controlled by side selector button
- [ ] Move controllers send +1 or -1, working to figure out best way to route use += and then scaling to control filter data
- [ ] still can’t get controllers to work i

Nov 10
- [ ] learning more about graph setups for control of patches for Move
- [ ] still considering porting to Daisy and building a box
- [ ] working out how to test within Max on laptop, once ported to Move there is no visual feedback, just have to keep porting over tests until it works
- [ ] Using midi in Ableton Move 
- [ ] AI lies about rnbo - accum doesn’t do what it says

Nov 14
- [ ] midin - midiparse - stripnote - sel (note number) - for bang from Move keypad. Phew. Can now get single messages
- [ ] infinite controllers send out cc 1 if you rotate right, cc 127 if you rotate right. Trying to change that to +1, -1 for accum
- [ ] ack - figuring out something in max then finding it doesn’t work in rnbo is a drag
- [ ] building loops in gen has too many errors in console to be useable
- [ ] list.nth 1 - to get second value in cc message (array.index 1 - in max)
- [ ] better - use ctlin to scale to +1, -1 then use 2 + to create tally, followed by clip 1 127. Phew
- [ ] Now have control over basics from Move, pads, LED’s and control knobs. Will need to learn how to do banks of controllers for each looper 
- [ ] Now back to working on looper, will investigate groove~ based loop. Not sure if I want 4 channels at same time or 4 unsynced loops. Best would be a sync/unsync button but…..
- [ ] looking at the looper graawaa created for Geoff Kaiser in 2014, has some errors now that may be beyond me, also codebox….
- [ ] 
Nov 18
- [ ] The noise test works, can add it to looper to confirm audio works
- [ ] rnbo looper pedal imported, has basic functionality though small buffer for now. 
- [ ] Feedback issues with mic input for testing but that’s ok for now
- [ ] Occasionally overdub freezes output in feedback loop
- [ ] 

Nov 20
- [ ] Moved  rnbo pedal looper to Building Live Loopers in Max chapter 7-5. Which does a rnbo looper
- [ ] Wasted a day with sel to filter midi inputs. It appears sel doesn’t like non consecutive numbers. I think.
having issues trying to figure out what the message ‘reset’ is in gen. Console gives me an error if I use it and the looper won’t work without it.

Nov 22
- [ ] on to looper test 7, with multiple versions updated to test
- [ ] figured out ‘reset’ message into gen is correct even though I get errors in console. Looper works.
- [ ] Overdub $1 works for overdubbing

Nov 23
- [ ] Basics are working, now considering what buttons are really needed. 
- [ ] Record/play
- [ ] stop/play or stop/reset?
- [ ] reset?
- [ ] direction 
- [ ] overdub
- [ ] kill overdub to insert silence?

Nov 24
- [ ] Don’t use Kaiser looper patch
- [ ] ‘reset’ is a message to avoid
- [ ] test looper 2 with codebox in laptop
- [ ] looper 8 works
- [ ] looper 8.1 adds better controls
- [ ] looper 8.2 adds overdub/erase through poke/peek
- [ ] 

Nov 26
- [ ] rebuilt looper from RNBO pedal basics
- [ ] added in poke to overdub along with an erase button
- [ ] the interface takes too many buttons, but it works
- [ ] rec, play, stop, reset, overdub, erase and clear as pad buttons

Nov 27
- [ ] realized I could use gate to route cc messages instead of - [ ] worrying about changing midi channels. 
- [ ] encapsulated looper with receive inlets for cc
- [ ] can’t figure out a clean way to control LED messages, its a mess
- [ ] no trapezoid fade ins means it clicky and glitchy but for now its kind of cool, maybe will redo it with a master crossfade knob

Nov 28
- [ ] added in a send to gigaverb
- [ ] added in feq shifter to each looper on cc knob
- [ ] gate is working, each row button now controls send for loop row
- [ ] knobs do volume, pitch, verb, freq shift
- [ ] may add in a send to tanh distortion later

Nov 29
- [ ] it works and is lots of fun
- [ ] mic is a great option
- [ ] sounds cool and a bit glitchy through speakers
- [ ] in future needs a way to use the screen to identify knob functions

Dec 2 - after final presentation
- [ ] Should have shown powerpoint of development but wanted to take the full time on demo
- [ ] When will I stop having more ideas about improvements?
- [ ] - [ ] use one knob to do combo pitch and freq shift in subtle ways - aka Wakefield enharmonicity shift
- [ ] add loop xfade from rnbo looper to smooth loop ends - gets problematic with overdub
- [ ] add 10ms fade in and fade out to input triggered by rec and OB
- [ ] tricky figuring out how to manage actions after record is hit, to stop recording and reset LED and record state, used [f 0] to turn off record and LED
- [ ] maybe have all LED’s be on at all times to indicate pad functions (so many LED's to loadbang)
- [ ] build master sync button - this is tricky. Maybe only let the top row function as sync. Hitting record resets buffer end so you could sync and keep sync'd only with overdub. I think
- [ ] use onebang to control toggles? Not the solution I want
- [ ] asking stupid AI now how to control the Move screen, might give me enough of a start to edit it to be able to label functions on the screen with actions. Also, now that I see how to do Lissajous with scope, would love to put a lissajous as the main screen until knobs and pads are hit
- [ ] Might remove the pitch reset pad column and replace it with something that would be cool with pressure sensitive control - send to freeze? granular? Something subtle that wouldn't become too repetitive?

 General thoughts
 - [ ] Maybe I should have audited this course given my show commitments
 - [ ] This is the first thing I've really built in Max, so much learning
 - [ ] Jeff Kaiser's book ended up a long red herring. Couldn't figure out why it didn't work and copying existing loopers didn't teach me anything
 - [ ] Copying and pasting bits of the RNBO pedals package, then asking AI for answers on 'how to' was surprisingly way faster and better. Made me thing of what questions I had to ask and puzzle out the flowchart and methodology. Trying things over and over taught me basic keystrokes that sped things up. Taking a course on Max would make my patch way cleaner, its a mess.
 - [ ] That said, If I clean up the digital clicks (which at first I thought were glitchy cool until....) this thing will be super useful and fun to have around.

Thoughts on self directed learning of Max
 - [ ] Generating Time is an excellent source but didn't directly discuss looping
 - [ ] The Kaiser book looked good but the examples didn't work without using 'reset', which Max kept saying it was illegal.
 - [ ] Using Max help or Max examples sometimes answered questions but often left out missing details that a beginner like me needs
 - [ ] I hate AI but getting it to answer specific questions 'how do I do a fade in/out', or 'how do I use poke to overdub' gave me instructions that were surprisingly clear for RNBO and gen. But there is no community
 - [ ] Missing too many classes late in the project was bad, the one class with the comment that Kaiser's approach was wrong allowed me to abandon that model and through copying and pasting the RNBO pedal bits I could make it work way faster. That could have saved me weeks.
