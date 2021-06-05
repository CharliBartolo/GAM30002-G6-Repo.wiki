# Outline
Meeting minutes are recorded during each meeting session. These meetings include but are not limited to scheduled discord meetings, unscheduled meetings and class sessions. The meeting minutes recorded start from week 9 class, 7th May 2021.

# Session minutes
### Week 9 - Friday 7th May

- Ice vfx looks good
- Hologram effect looks good
- Heat distortion is hard to see, but otherwise good blur effect
- Raygun script could instantiate and delete these effects at hit locations after lifetime
- HDR light stuff for reveal lighting, limitation of only one per mesh at this point
    - Charli will try and help Matt with this, despite not knowing much about graphs
- Doors need to be remade for squarish design
- Removing frost / freeze, ice make slide, heat make rise
- Bunker info -AD224  Times: Wed 1-5pm, Fri 9am-1pm, available now (?)
- Suggestion: Pieces of rock don't fall, sides of doors slide away, top goes up
- Shaun's diagram idea
 
- Gun itself cant effect environment, only crystals do
- Small crystals can do very small AoE effect of heat/ cold
- For alpha, need a tutorial, some detail (i.e. not just boxes), couple levels, and playable.
- Change Request - Negative and positives for what? Problem or solution?
    - Have a way to raise problems without solutions
    - Explain current situation
    - Needs work, particularly regarding meeting structure.
    - Do you have a proposed solution?
- Having online meeting minutes accessible for everyone helps keep changes / updates transparent for everyone
- Music was very good!
- Very keen to see outcome
- Rock music, depending on drums, change hit velocity / add reverb
- Single platform can move up down or left right by shooting power station thing
- Have one machine that controls a bunch of platforms, or different machines control individual platforms
- Just start by building one platform, one control station and see if that works
- Use lights on platforms to indicate travel directions
- Get the old stuff working, new stuff comes later
- Once we have that, we can throw levels together and see what sticks
- Matt wants to throw scripts and stuff together, will contact programming team and design team over weekend
- Lights still problematic for one mesh
- Also Temperform is a name we can't use
- Thermodynamics is an applicable word
- Thermofrost?
- GAM peer review = officially, review GAM members
- Door
- Jason pushes current moving platform stuff, Charli can use that for door stuff
- Menu stuff is going okay, reticle has been left for a bit but is still mostly functional
- Idea for ending from Elliot: Send out distress beacon, people come but also aliens!1!?
- Journals: research logs, short and sweet ideally, lore stuff
    - Holopads, symbols,
    - Pause while reading notes / logs
    - Put stuff in chapter 4 of GDD
- Get thematic sounds for game
    - Potentially consult Aiden for sound advice
    - Have Aiden playtest (if up for it)
- Game due Week 13 (June 6th)


### Week 10 - Monday 10th May
Potentially move to URP, HDRP causing issues for Rayner and it is not being fully utilised.
- Laptop is Rayner’s only computer to use.
- Toying with the angle method spoken about on Friday.
- Reticle to be discussed in SWE meeting, and to be pushed.
- Menu done.
- Platforms passed to Charli, Jason working over the weekend.
- Pause functionality is complete, marked as done on Trello.
- Sprint 03 IS being updated to Friday 14th May.
- People were working on assignments, busy week.
- Michael with Room 2 drafts.

Room 2
- Taken notes from Portal to have inspiration on how to best design early levels based on a tutorial level.
- Design kept in line with the discussions on Wednesday 5th.

Room 3
- This level is limited by script issues, not being built at the moment. Will likely be reworked to accommodate the limitations.
- Layout of the full tutorial + rooms 1 & 2.
- Narrative writing not yet worked, stuff to be done for Friday’s class.
- Sound document for Aidan to be done by Friday/Sunday.
- Object scaling to be looked at, some are at like 200% scale.
- Second lights on the same mesh does not work with the texture masking with Matt’s script. Will likely need a fix down the line.
- Controller needs to be tweaked, the player is too floaty and slippery themselves.
- Rocks keep a slippery effect even when they are not cold.
- Matt will be thinking about lights tonight.
- No group sessions in the AD building yet, save for winter.

### Week 10 - Wednesday 12th May
- Focus rooms on blue/red predominately to allow for the music to be more focused in particular rooms.
- Made the first room just blue and the second room just red, not changing mechanics, but making them visually louder in their theme.
- Cave textures to be dulled more, currently their height and normals are too detailed and are overly distracting.
- First and second rooms have been blocked out on Unity. In the same scene as the tutorial, extending from it.

### Week 10 - Friday 14th May
- Blue crystal slip effect looks awful for platforming
- Should crystals effect platforms?
               - We use machines at the moment to move platforms, shoot blue = move sideways, shoot red = move up

- Crystals constantly powered by laser?
- Red dot in switch, red beam flips switch up
- Shaun: "If we want it about crystals, put crystal in switch"
- We want platforms that MOVE crystals
- Platforming on slippery platforms may be painful
- Crystals perform dual functions?

Shaun seems confused with our approach
- "If you're talking about sliding, why does it go left right"
- "Your game is not really about hot and cold anymore, it's just two power sources."
- "Hot goes up makes sense, cold going sideways doesn't."
- "Either hot and cold, or alien tech, probably can't have it both ways."
- "We've gotta relate it to something in the world here" i.e. magnets
- "When you fire blue, keep beam horizontal, when red, keep beam vertical"

Continuing
- Player controller is a bit flimsy with slopes and the like
- Use switches / levers for up/down, left/right movement
- Cross bar, left and right bars fill when blue, up and down bars fill when red
- We are no longer Hot And Cold, we are Alien Tech
- Careful with preconceived notions of hot / cold
- A lot of stuff has been missed in the GDD, and it desperately needs to be reviewed ASAP
- Reviewing on Monday
- Music sounds pretty good still
- Maybe more alien stuff since we're leaning into that
- Look into exposing variables inAirMovementSpeed, velocityCap, slope / step detection, physics
- Scale things down, make them uniform
- Think about different colours for energy types (since we're no longer hot cold)
- Also, please test levels while designing to see if they work at all
- Put crystals in the things you shoot for better affordance
- Trello card change log meeting stuff should be sorted as any other task, note on change log
- Ping everyone when change is made
- Rayner's working on getting FMOD added in addition to FMOD docs
- JSON saving stuff for value tweaks in scripts / music / paint values

### Week 11 -  Monday 17th May
Review GDD
No longer temperature manipulating, now matter manipulating
 - Alien Debris in place of rock platforms
 - Better indicator that objects can be hit with beams
 - Something on the gun / hologram to indicate objects can be interacted with by shooting?
        - Added to GDD
 - Floating crystals?
        - Charged by outside beams / held in place by outside beams
        - Image and description attached to GDD
        - Uncharged ones stuck in ground / unmined
 - Surface vent removed
 - Water stuff removed
 - Removed small crystal stuff
 - Building removed
 - Burning holes removed
 - Hot springs removed
 - Interactables charged replaced with current switch implementation    
 - Energy bar is now Player Radiation State bar?
 - Pressure switches on roof?
-Sound stuff
    - FMOD would take longer to get everyone set up with
    - Default Unity sound stuff would be much simpler
    - Rayner will explain in more detail later
    - Elliot willing to look into it with Rayner 
    - Unity is still pretty feature complete
    - Less intense main menu music would be nice
    - Main variant track for main menu would be nice?
    - Fill out music review form, more of a formality
    - Percussion to main ice variant?
    - Have drum track and main track separate to layer it in-game

 - Continue reviewing GDD tomorrow 6:30pm
 - Address video presentation after

### Week 11 - Tuesday 18th May
Narrative Review
- Must escape in a hurry
- Checkpoints: Diaries, fires, flagpoles, any could work
- Doors: No longer frozen over
- Alien Tech: Computer interfaces contain logs
- Machinery (Noncrystal powered): No longer powered, or hazardous
- Machinery (Crystal): Different operations depending on the crystal powering it
- Boxes in place of rocks?
- Logs/records and analyses on crystals untouched
- Bridges, railings, structures
- Player
    - Human antarctic explorer
    - Aliens, expressed through lore and/or props
- Levels in general
    - At the moment, trying for tutorial / single path
    - These are scalable and can be used in tandem later for
    multiple solution rooms.
    - Powered crystals could turn off/on over time, or be swapped?
- First level
    - Having blue beam powering it means player can't swap it, keeps
    consistent with current rules


### Week 11 - Friday 21st May
- Friday, Come half an hour early for unofficial playtest
- Movement, let players lock on to platforms if they wanna land on it
- Work on conveying properties through environmental design
- Always be efficient with designs
    - Use as much as possible to convey state
- Practice judicious redundancy
- Frost / heat gathering on gun to convey player state
    - Shudder or steaming on gun, sound feedback too
- Music form filled in
- Sprint goal
    - 8pm Thursday
- Fix scaling
    - Use empty parent object of large scale, throw everything
- 11am tomorrow - Design Meeting
- Rayner and I meet on 11am Sunday to discuss tweaking and task splitting - attend if you have playtest data or design contributions
- Monday - 3:15pm to finish Level design, well and truly assign tasks for audio and everything else
- Another meeting again on Thursday, 
- Trello card updates: Any tweaks / suggestions included under same card. (e.g. Title is "Issue: Player feels too slidey on ice", include
    suggestions and updates in comments / checklists, move to review when you feel you've addressed it well enough) 
- Review Trello use at some point
- For the weekend at least:
    - Charadey will implement IConditions
    - Jason will work on death / death zones

- Tweak list
    - Camera tweaks (i.e. footstep sway, camera sway when dropping, jump sway)
        ~Could just use a spring joint?
    - PlayerController tweaks (player too slippery in ice, )



### Week 11 - Saturday 22nd May
Level design meeting minutes - 22nd May - Week 11.

 - Week 12 - Demo is the playable scene for Friday 28th May (Week 12) during class.
 - Red light moved to the left to allow the light to influence the left shelves for the player to jump on.
 - Pressure pads for the key object:
    - Indent on the ground as an indicator.
    - Players can interact with the pressure pads.
    - 3 keys to unlock the end exit door.
    - Different pressure pads to unlock separate paths.
 - Pressure pads + red/blue crystals as the main components to engage with.
 - Cylindrical room that has the theme of a spiral staircase to go up, knock a big box down to the ground level and put onto a pressure pad.
 - Using the pressure pads in the main room opens up 2 paths, one left and one right.
    - Rectangular blocks rise for the left/harder path, door on the right opens for the easy path.
    - This gives players an opportunity to try the harder path, if they feel uncomfortable with it, they can take the easier route through the door.
 - Design meetings to be split with level/visual/etc, with pre-meeting agenda/breakdown to be posted ahead of time.

### Week 12 - Monday 24th May
 - Week 12 - Demo is the playable scene for Friday 28th May (Week 12) during class.

 - Red light moved to the left to allow the light to influence the left shelves for the player to jump on.

 - Pressure pads for the key object:
    - Indent on the ground as an indicator.
    - Players can interact with the pressure pads.
    - 3 keys to unlock the end exit door.
    - Different pressure pads to unlock separate paths.

 - Pressure pads + red/blue crystals as the main components to engage with.

 - Cylindrical room that has the theme of a spiral staircase to go up, knock a big box down to the ground level and put onto a pressure pad.

 - Using the pressure pads in the main room opens up 2 paths, one left and one right.
    - Rectangular blocks rise for the left/harder path, door on the right opens for the easy path.
    - This gives players an opportunity to try the harder path, if they feel uncomfortable with it, they can take the easier route through the door.

 - Design meetings to be split with level/visual/etc, with pre-meeting agenda/breakdown to be posted ahead of time.

### Week 12 - Tuesday 25th May
 - Substance has shit licensing.
 - Need substance materials for hot/cold states.
 - Global colour script for changing the crystal colours.
 - This will help reduce the materials in the directory.
 - IceShader to be used on more things.
 - Art to be built:
     - Tone down the height map on the ice material. - Lachlan
 - Source more substance materials. - Lachlan
     - Building a couple more cave block pieces. - Lachlan
     - Previous Scene (not high priority) - Alien pillars in caves. – Lachlan
     - Handrail on the upper pathway for the pressure pad. – pending pathway
     - Upper pathway for pressure pad. -  Matt
     - Fallen stalactites for the pillars in the main room. - Lachlan
     - Stairs -Matt
 - Pressure pad - Michael
     - Structural pieces and panels - Matt
     - Environmental elements
     -  Alien specific props - Matt/Michael
 - Implementing ready-made props - Matt
 - Applying materials to current props - Matt

 - Symbols are great.
 - Changes with colour to help the crystal symbols.
 - Vertical crystal shape made more vertical, clearly defining it apart from the horizontal one.
 - Dark Souls as potential inspiration for the presentation of lore.
 - Environmental storytelling over the winter break and semester 2.
 - Michael to help with the model creation for the pressure pads.
 - People will be in the bunker tomorrow.
