# Knobcon 2018 Presentation!

Follows on this page is the text of the document I used for my Knobcon lecture that I gave on September 9th, 2018, Sunday at noon.

Summary: an overview of aesthetics, description of wabi-sabi, the Japanese aesthetic where aspects of beauty can include imperfection, unfinishedness, and impermanence. Then there's some explanations of how I arrived at my synthesizer building system and some strategies others can use.

There's quite a bit of material I didn't go over in the lecture -- sources, basic strategies, pitfalls, so jump to that section [here](https://github.com/ozerik/Juanito-s-Modular/wiki/_new#parts-buy-in-bulk).

## [Here's the presentation I gave](https://ozerik.github.io/img0.html).

***

# Yes! You too can build a sophisticated, radically personalized synthesizer with old pallets, paper bags and tin cans. Let your imagination — not your budget — be your limitation.


Philosophy behind building your own radically customized DIY synthesizer:

The synthesizer world has left us behind. There’s no room in the cutting edge of digital synthesis and digital audio workstations for monophonic analog synthesizers. Most music on the radio never went through a non-emulated diode-ladder voltage controlled filter. It’s all just ones and zeroes at this point.

Analog synthesizers are technologically obsolete. Most of the circuit designs in my synthesizer were well understood before I was born. This ground has already been trod. But of course we’re talking about music here. Wooden violins are technologically obsolete when you look at the superiority of modern composites. And yet, just as synthesizer conventions are full of knobs, orchestras are full of wood. 

Music is about artistic expression, it’s about the interaction between a human and their environment, the urge to create something evocative with sound. Technological innovation doesn’t make previous artistic tools obsolete, it just creates new opportunities. 

## Post-optimal.

Middle C is approximately 261.626 Hz. Treble C is approximately 523.251 Hz. A modern digital synthesizer can do this exactly, I imagine to arbitrarily exact precision. That’s optimal! Exact pitch is scientifically superior, and yet even the Yamaha DX7, the first commercially successful digital synth allowed the user to detune the oscillators. Clearly there’s value in imprecision. That’s post-optimal.

Every new musical technology instantly creates nostalgia for the technology it “replaces.” The raw sound of a pure analog synth can probably be replicated digitally, but the way the artist interacts with the instrument is fundamentally different.

So what about an instrument that can hurt you?

What about an instrument that destroys itself?

How about this 350 pound steel wheel that’s basically a MIDI trigger?

John Cage with his orchestra of AM radios!?

Here’s a “score” for a piece of music that will end up sounding….? Nobody knows until it’s turned on.

Technology has left us behind, but artistic expression with analog devices hasn’t gone anywhere! Even the most refined, lowest-latency interfaces with a digital synth can’t duplicate what happens when you twist a VCF’s resonance potentiometer past the point of oscillation and make it scream. This happens to be literally true -- the diode ladder filter in the Roland TB-303 has five “rungs” that interact dynamically with each other, each adding exponentially to how difficult it is to emulate. It can’t be done in real time, but the analog device just… does it. Without a thought. Literally without a thought.

When a post-optimal device clicks, pops, shrieks, or possibly explodes, that might be incredibly expressive. When you’re trying to drag some particular sound out of a circuit that you built using paper bags and old pallets, and you get a surprise that sounds amazing, that is the magical moment that artists yearn for.

Don’t be afraid of a noisy filter! Don’t worry if your oscillator changes pitch with temperature! Don’t be scared of a potentiometer that scratches when it’s turned, or a knob that does nothing for a quarter of its range!

## Intro to ME
Hey, my name is Juanito Moore. I’m a dad and husband. I’m an amateur musician and silicone luthier. I didn’t go to school for any of this stuff.

Other important things to know about me:

One time I built a fixie. (out of an old bicycle)

One time I built a bunch of cabinets and shelves. (out of old pallets)

One time I built a scooter. (out of old scooters)

One time I drew a picture. (of my scooter)

One time I did a demolition derby.

One time I led a Zumba class. (I lead three Zumba classes a week)

Here’s a picture of my dad. Possibly the most valuable lesson he ever taught me was this: Do not be afraid of trying to do something you do not know how to do.

# Fear Not.

As soon as you make your first solder joint, you are an experienced solderer. As soon as you design your first simple circuit, you’re an experienced electronics engineer. As soon as you build your first oscillator, you’re an experienced synthesizer builder!

Having said that, experience is a spectrum, from zero on up, so don’t get cocky. You will screw up. A lot. Experience is the greatest teacher. Failures are actually discoveries of yet another way not to do something.

“I have not failed 700 times. I’ve succeeded in proving 700 ways how not to build a lightbulb.” -- Edison

I hope to introduce you to a method of circuit design, prototyping and even production that is reliable, permanent, easy, and as cheap as possible. Nearly free.

It’s not a breadboard or a perfboard or a stripboard or a printed circuit board, it’s a..... freeboard? Freestyle circuit building?


## Intro to my synth

Sometime in 2016, a friend showed me a small Korg Littlebits set. Not knowing anything about synthesizers besides the sound (which I LOVE LOVE LOVE) and the mysterious word “modular” I started misguidedly searching for “DIY Littlebits.” My first noisemaking circuit was the famous Atari Punk Console. My second was a LDR controlled CD40106 oscillator. These circuits were built point-to-point using bits of plywood as a foundation. I imagined connecting these “modules” to each other, and moving them around as necessary,  maybe on a velcro-covered board, to get the sounds I wanted.

My wage-earning job is the night shift in a residential youth home cleaning and doing bedchecks. That is also where I build all my electronics. It’s a hostile EMF environment -- low ceiling, lots of fluorescents), so all my circuits had lots of mains noise. I needed grounded enclosures, and my wage-earning job doesn’t pay very many wages, so I needed something affordable. And that is how I arrived at tin cans. Which are free.

Eventually, I came to the inescapable conclusion that my modules needed to be installed in some sort of semi-permanent arrangement. So I built this frame out of old pallets. Turns out carpenter’s glue and strips of brown paper bags, wrapped tightly around the cans, can be a sturdy way to stick modules together.

However...

I would *NOT* recommend using tin cans as enclosures. They are usually round, which limits how you can put them together, and “round” is not always a convenient shape for faceplates. A better choice would be to start out with some sort of frame in the spirit of the Moog or Eurorack format. Nothing is stopping you from using those exact formats, even. Faceplates for your modules will not be as free as tin cans, but sheet aluminum isn’t horrifyingly expensive, and thin plywood is kind of cheap. Famous Youtuber and mad scientist Look Mum No Computer has built truly amazing DIY synthesizer cases, and a very impressive collection of modules to install in them. Look him up.

My first love in building electronics is point-to-point. This is where you solder components together with no circuit board, no breadboard, no substrate at all, just resistors and caps and diodes and integrated circuits soldered together. It takes some practice to get it looking neat, and some bravery to cut your component leads short enough to not sometimes bend and short circuit against each other.

When I discovered you could build world-class “Gainclone” amplifiers with a $7.00 chip and half a dozen resistors and a couple bypass caps, I started building more amplifiers than any sane person would ever need, all point-to-point. That many amps are useless without line-level crossovers, so I started building three-way Linkwitz-Riley crossovers point to point, which culminated in this ridiculous, yet beautiful circuit.

With stereo crossovers, there’s a great deal of repetition and symmetry, which makes very pretty constructions possible. Analog synthesizer circuits are usually not like that, and most of them use larger microchips than eight-pin dual op-amps, so eventually I needed some sort of circuit board. I tried solderless breadboards, which can work great, but they’re expensive and reusable, so using them for a permanent circuit is a shame. Pad-per-hole circuit board is great, but it’s not free, and your layout is restricted to the available grid of holes.

I have never used stripboard.

The first professional-level synthesizer circuit I successfully built was the kick drum voice from the Roland TR-808. First I built it point-to-point. Fail. Then I built two on pad-per-hole board. Fail fail. Then, frustrated, I printed out the original schematic of the circuit and then placed each component on the printout exactly where it was supposed to be, and soldered them together like that. SUCCESS!!!

That was my first circuit built on paper, and it’s what I still use.

Here is the actual construction technique I’ve used for virtually all the circuits in these modules:

1. A three-layer card of shopping bag stuck together with carpenter’s glue (nothing wrong with using cereal box I guess, but the printed side would distract me)
2. A bare copper wire along the top edge of the card for +12V
3. A bare copper wire along the bottom edge of the card for -12V
4. All ground connections get made on the other side of the card from the components. A thumbtack is the only holemaker you’ll need.

It works! The paper card is easy to work with. You can write small notes on it, like “RAMP CONNECT” or “1V/OCT TUNE” next to trimmers. 

Getting the circuit mounted securely to your faceplate can be a challenge. Each individual project might require a different solution. I usually use three or so solid-core wires from the ground areas of the faceplate to the ground-side of the circuit. Using solid-core wires to connect potentiometers or jacks to the circuit can be risky if there’s a component whose leads might bend, fatigue, and break. Almost all my module failures have been due to more rigid wires coming loose from where they attach to the circuit.

## Tools

Every circuit in here was built using a crappy Harbor Freight 30 watt soldering iron. First thing you should do with those things: throw away the tip. It’s made of rust and toenail clippings, and plated with some magic metal that refuses to stick to solder no matter what. Buy pure copper roofing nails at a hardware store, cut off the heads with wire clippers, put a longer screw in the soldering iron, and use the nails as soldering tips. When they corrode and get pitted, you can slap a new one in if you want, or you can squeeze them sharp again with a pair of pliers. When you squeeze them sharp instead of filing them, you’re work-hardening the copper, which makes the point last a little bit longer. I would prefer a higher-wattage iron for some jobs, but most of the time, this one is just fine.




## Parts (buy in bulk!!!)

All my parts come from AliExpress. The only problem I’ve ever had was a bad batch of CD40106 chips. $4.00 for 100 chips is suspiciously cheap.

Buy lots and lots of resistors, diodes, and capacitors. Especially bypass capacitors. Get yourself a bag of 1,000 ceramic disc 100nF caps and they’ll last you a long time.

Get some NPN and PNP transistors. I like 2N2222 NPNs just because of the number.

Get yourself a whole lot of op-amps. Almost all synthesizer circuits use TL074 or TL072 op-ams. They are excellent multi-purpose op-amps that sound just great. NE5532 op-amps have better noise characteristics, but their input impedance is much lower, which is bad for some circuits. They also have toe-to-toe diodes between the inputs, so if you try to use them as comparators or very-high-gain amps without resistors, you’ll literally blow them up. I have literally blown up LOTS of NE5532s this way.

Assortments of ceramic disc capacitors are fine for tiny to small value capacitors. I don’t have golden ears, so ceramic discs are okay in the kinds of weird electronic circuits we’re building. If you have golden ears, you may spring for poly or mylar caps. There are some circuits where you should use nice film capacitors, like as the timing capacitor of a voltage-controlled-oscillator, but I haven’t noticed that any particular capacitor sounds any better or worse in VCFs or voice modules.

I’ve amassed quite a collection of 4XXX series CMOS integrated circuits. They’re very commonly used in synthesizer circuits.

LM13700 chips are dual CA3080 chips. OTAs. Very common.

PT2399 chips are delay chips that are a ton of fun. Great to play with live.

The PT2399 chips need 5V power, so I always use adjustable DC voltage regulator modules. Many schematics call for LM78xx regulators, but these are wasteful and unreliable in my experience.

NE555 timer chips are commonly used for rough noisemakers, timers, and envelope generators. They’re cheap, but there are more refined CMOS versions of this chip that are better in some applications. One circuit in particular was a very discouraging failure the first eight times I built it until I finally bought the exact specified TLC555 CMOS chip

Get plenty of potentiometers. This might be the most pricey part of my synthesizer. Each pot costs about a quarter. It might be worth it to get sealed potentiometers, since the way you PLAY a synthesizer is by twisting the knobs, and if the contact is dirty, the sweep might be noisy.

*I personally use RCA jacks for all my interconnects. This is a very personal choice. A more typical choice would be ⅛”  or ¼” audio jacks, but that kind of patch cable is not easy to find in your parents’ junk drawer. RCA cables are everywhere, shielded, and probably you can get basically infinity of them for free. RCA jacks are also the cheapest option on AliExpress, and are super tough. I’ve never broken an RCA jack, but I’ve broken lots of audio jacks. Also also the way they connect is better -- it’s easy to get the signal connector to make contact without knocking against the grounded sleeve part. Important when live-patching.

Keep your components organized and labeled.



## Power!?!???

I’m using two switching 12V power supplies wired plus-to-negative for ground. Dual-output power supplies are common on AliExpress, and should work okay. Audio amplifier-style power supplies are made of large transformers and lots of capacitors, which would create very exciting sparks and smoke and possibly fire in the likely event that one of your modules had a short somewhere. It’s a very good idea to use a switching power supply with built-in short circuit protection for your DIY synthesizer projects.



## Pro tips???

*Use large globs of sticky-tack to hold your projects in place while you’re working on them.
Use decent quality, thin solder. My personal choice is Kester 63/37 44 Rosin .025, even though it has lead. Wash your hands before you eat or touch your face.
*Use ribbon cables scavenged from old computers any time wire management is important.
Ribbon cables are great to split up for individual conductors as well, especially if you need something very small. 80-wire IDE cables are a favorite of mine.
Power bypass capacitors can go from rail-to-rail. I put one 100nF disc capacitor between the + and - voltage pins on every chip that needs bipolar power.
Star grounds!!! One of the cool things about arranging your circuit so that the grounds are all connected on the back of the project is that you can make a perfect star ground if you’re so inclined. It usually won’t matter, but if you want to send subtle, musical signals through a circuit, having all the ground connections meet at one common point can keep signals from interfering with each other in unpredictable or noisy ways. Audiophiles love circuits with star grounds.

If a wire needs to carry any current or be structurally strong, I like using solid-core network cable wires. All my power carrying wires are network cable conductors. My standard is white for ground, red for positive, black for negative.




## Pitfalls to avoid???

Don’t use NE5532 op-amps as comparators or high-gain amps.
Don’t omit bypass capacitors on the power pins of ICs. Some chips will actually self-destruct if you don’t bypass their power rails. 



Where to get designs

Google images! Schematics are everywhere. Some are cleaned up or even completely redrawn. People want you to build these circuits!

[Eric Archer](http://www.ericarcher.net/) is a guy who’s got some nice redrawn 808 circuits and even perfboard layouts. He wants you to DIY up some 808 beatz!!!

[Thomas Henry is a genius.](https://www.birthofasynth.com/Thomas_Henry/TH_main.html) I’ve got more of his designs in my synth than anything else. If it's not from an 808, 303 or Polyfusion, it's probably a Thomas Henry design.

Ken Stone’s [Cat Girl Synth pages](https://www.cgs.synth.net/) are filled with excellent designs.

[Rene Schmitz](https://schmitzbits.de/) has some excellent designs, with a lot of common sense. If you're really trying to get your hardcore DIY module to have temperature-accurate 1V/oct, take a look at the work he's done to solve that rather sticky problem.

Electro-music.com is a forum where lots of really smart synthesizer people hang out.

Hackaday’s [Logic Noise series](https://hackaday.com/2018/05/30/friday-hack-chat-logic-noise/#more-310364) is an excellent step-by-step journey into making sound with circuits.

[Rod Elliott](http://sound.whsites.net/projects.htm) has the best clear-headed thinking about sound and electronics I've ever encountered. Everything he writes is insightful, but he doesn’t really talk about synthesizers. He's got some PT2399 schematics, some VCA thoughts, and plenty about filters. Read the smartness he's got to offer!

References: [Nicholas Collins](https://www.nicolascollins.com/handmade.htm)
Ezra Teboul, [Silicon Luthiers: Contemporary Practices in Electronic Music Hardware](https://drive.google.com/file/d/0B5wdJHDs4_3ISmFvOW42Z3ZQMlE/view#_=_)