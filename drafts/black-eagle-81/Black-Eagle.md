# How I got a suit of power armor to look back at you

This is Black Eagle, Unit 81.

Look at the one on the right. Give it a couple of seconds.

[![Play the 16-second loop. The armor on the right turns to look at you. At three seconds its paint gives way to a moving wireframe. The drawing stays still.](media/01-Poster.webp)](https://psdwizzard.github.io/carytown-after-rain/drafts/black-eagle-81/media/01-Still-Watch-Topology.mp4?v=three)

If you read [my article on the Bruiser](https://x.com/PSDWizzard/status/2131151980529860790), you’ve seen a lot of these sheets. I have the agents put the concept art on one side and a render of the model on the other so I can draw on it and send it back.

I thought it would be kind of funny if you were looking at one of these and, after a couple of seconds, it looked back at you.

The Bruiser is a robot. This one is supposed to have somebody in it. I had to keep reminding the agents of that while we were building it. It ended up being a pretty good instruction for animating it, too.

I’ll go over how we built it, what Claude Fable 5.2 did in AnyPainter, what I changed myself and how the animation works.

## What I used

- Nano Banana 2 on [fal](https://fal.ai) for the initial concepts and Nano Banana 3 for the individual pieces.
- [AnyMachine](https://github.com/apekshik/anymachine), the hard-surface modeling workflow we developed at fal, and [Blender 5.2](https://www.blender.org/). The agents wrote Python to build the model, rig it and animate it.
- [AnyPainter Studio](https://github.com/kenneth705/anypainter) for texturing. This is the software I designed so an agent and I can work on the same layers. I specifically asked for Fable 5.2 to do this part.

## 01. I kept complaining about the neck

Here’s what I had in mind going into Black Eagle. That’s my concept for the Bruiser on the left and the final textured model from the last article on the right.

![The Bruiser at the same height in both views. The original concept on the left has a sloping drill arm. On the right, the finished model is wider and the arm hangs nearly straight down.](media/01b-Bruiser.webp)

Look at the arm with the drill on it. In the drawing it angles out from the shoulder. On the model it hangs almost straight down.

As much as I love the concept art, it really did drift from the original design and I wanted to see if we could keep this design closer to the original concept.

Black Eagle is my own take on Fallout power armor, somewhere between what you get toward the end of Fallout 4 and the Enclave armor. This is a personal project.

Out of five designs, I liked Black Eagle, minus the big hood that came up over the helmet. I liked the way the helmet sat down in the collar of another one called Needleback.

On the Bruiser I’d given each piece of armor on the arm its own color and marked the plane changes in green. We tried the same idea here. Here’s the first Black Eagle model, before we had the separate references. I drew right over both pictures in red.

![My red lines on the concept and the first model. Follow the top of the chest out to the shoulder.](media/02-Redlines.webp)

> “The head, for the most part, is fine.”

> “You’ve got straight angles into the shoulders. It needs to become curved into the collarbone. Look at the lines I drew on this. Look at those contours.”

I was complaining about his neck and drawing on his chest.

Follow that red line out from the middle of the chest on the left. It curves up under the shoulder, and the shoulder goes back behind the neck. On the right there’s a flat surface with a head sticking out of it.

You could shorten the neck all day long and you’d still have the wrong chest.

## 02. Take the picture apart

The drawover helped, but it only got us so far. Follow my red line back under the hose. Where does the chest plate end and the collar start?

Rather than draw over the whole suit again, I asked the agent to take the original sketch into Nano Banana 3 and show me each piece of armor by itself. We got 16 separate images.

![The original blue Black Eagle concept and 16 isolated armor studies, from the helmet down to the boot.](media/03-Parts.webp)

Look at the second and third pieces across the top. There’s the collar by itself. Right next to it is the chest with the collar out of the way. Now I can point to the edge I want changed.

The agents used those pictures and my red lines to model the pieces in Blender. Then we put them together. With the helmet and shoulders back on, could I still follow that curve?

Here’s what came back. The one marked 02 on the right is the first fit using the separate pieces. He’s still blue. We didn’t change the paint until later.

![The sketch and blue Black Eagle Model 02, the first fit using both the redlines and 16 part references. The chest still ends in points and the shins narrow above the boots.](media/03b-First-Parts-Fit.webp)

We still weren’t happy with it. We’d made the shins longer, but look how skinny he got just above the boots. And the curve I’d drawn on the chest still came to a point on either side of the helmet.

On the first model there was a plate that stuck out on the side of the thigh. That shape was supposed to go **into** the thigh and curve around the knee.

Keep the original drawing up next to the pieces. Look at how high the armor on the hips comes up. It almost touches the bottom of the chest. There’s a fairly thick waist in there. You just don’t see much of it.

I also had an independent agent reviewing the work. One of its early suggestions was to shorten the legs. I wanted the shins **longer**. We lengthened them, curved the inside of the calf, tapered the boots at the heel and turned the feet out 15 degrees.

The last sculpt review gave it 8.5 out of 10 for matching my drawing and 7.5 for the modeling. The reviewer still didn’t like the ridges on the calves. I can see what it was talking about.

## 03. Which piece goes with which bone?

He’s a little over eight feet tall. There are 1,078 modeled pieces and 52 bones. You don’t need a bone for every bolt.

![Left arm, colored by the bone each piece follows: 35 pieces at the shoulder, 26 on the upper arm, 34 on the forearm and six on the hand.](media/04-Rigid-Groups.webp)

All 35 orange pieces move with the collarbone. The 26 blue-green ones move with the upper arm. The fingers have their own bones.

Each piece is weighted 100% to one bone. Bend the elbow and the two shells move past each other. If you blend the weights across that joint the way you might on a person’s arm, you can get a steel plate that bends.

This is also why I wanted to see him walk and close his hands. You can hide an awful lot of bad decisions about how the pieces fit together in a still render.

## 04. Why doesn’t it look like painted metal?

Once I liked the shape, I gave Fable a new reference just for the paint. Graphite, burnt orange, the cream 81 and the little tally marks on the forearm.

Fable built a layer stack in AnyPainter. There’s even a little of the Bruiser in it. We reused his cast iron texture for the fine surface relief under the paint, without using the color or the metallic value of the iron.

My feedback when I saw it:

> “It’s too shiny. It doesn’t look right. It doesn’t look like painted metal. It looks like something else and I’m not sure what it looks like but it’s not right.”

Look at the little chip below the 1.

![The same chip under the 81, shown lit and in the base color, roughness and metallic channels. The number disappears in the metallic channel.](media/05-Paint-Chip.webp)

My favorite part of this image is that the 81 disappears in the metallic map. The cream paint and the dark paint underneath it are both paint. The little white spot is where you’ve gone all the way through to the steel.

Roughness does a different job. It controls how tight or spread out the highlight is. You can have shiny paint. You can have dull metal. Turning the roughness up on the whole guy wasn’t what I wanted.

The 81 and its orange drop shadow are two separate stencils. The wear goes on top of them. Fable used a curvature map to find the edges to chip and a cavity map to put grime in the recesses. Some chips only go as far as the red oxide primer. Others expose steel.

## 05. Let me have the mouse

At this point I asked the agent to stop working on it and open it so I could make some corrections.

I turned the Cold rolled plate layer down to 9% opacity and turned off Argent pewter and Polished iron rounds. Look at the back of his hand. Same model, same light.

![Before and after my layer edits. The back of the glove changes from bright silver to nearly black, with a thin bright edge.](media/06-My-Edit.webp)

I still wanted that little bright line around the edge. I just didn’t want the whole back of the glove to be silver.

And if you read the Bruiser article, yes, I turned off Heel and sole dirt, too.

I saved version 6 and noticed the eyes were the wrong color. I gave that part back to the agent. It put the amber lenses on their own layer and left my edits alone. That’s version 7 on the right.

That’s probably the best example I can give you of why I built AnyPainter. I could spend another hour trying to explain what “something else” looked like, or I could go in and turn off two layers.

The final stack has 44 layers. For the model they’re baked down to one set of 4K textures: base color, a normal map and a map with occlusion, roughness and metallic in the red, green and blue channels.

## 06. How the animation is done

The video at the top is a Blender animation. We didn’t give the picture to a video model. The agent wrote a Python script that poses the bones and bakes the motion into a Blender action called Still Watch.

There are two breaths in eight seconds. The script uses a sine wave and changes the timing so he takes a little longer to let a breath out than to take it in. The second breath is smaller.

The chest tips back and the collarbones come up less than a centimeter. The upper arms rotate a little in the other direction so the gauntlets hang down. The hips, knees and feet stay put. You don’t scale the breastplate up and down to make him breathe.

I asked for subtle. On the first pass the helmet turned 7.2 degrees. It was so subtle I had to ask for more.

Here’s the part I like. The camera is 20.3 degrees off to one side. Turn the helmet 20.3 degrees and he’s looking right at you. Here’s the timing if you start at frame 0 in Blender.

![Two frames and the turn measured from the Blender rig. The helmet turns 20.3 degrees. The chest follows a little later and only turns 2.85 degrees.](media/07-Still-Watch-Timing.webp)

- **0–2 seconds:** Let him breathe. Give people time to think they’re looking at a still.
- **2–4 seconds:** Turn the head. Start the chest about half a second later and only turn it about 3 degrees.
- **4–5 seconds:** Hold the look.
- **5–8 seconds:** Ease him back into the starting pose.

If you’re doing this with an agent, ask for those two stills before you render the whole thing. Does he look like he’s looking **at you**, or just turning his head?

For the video I cut in at frame 36. He’s looking at you about two and a half seconds in. At three seconds the paint starts coming off. The next time he looks at you, you’re up close and you can see the wireframe.

Look at the bottom of the helmet as he turns. Then look at the collar. That’s the spot I was drawing all over in red.

![Close-up of the helmet and chest in the middle of the turn. The edges follow the brow, wrap around the lenses and drop into the collar.](media/08-Wireframe.png)

You’re looking at the edges in the Blender file. The suit has 172,120 quads and 9,198 triangles. If I showed you the game mesh instead, you’d see an extra diagonal across every quad. That’s 353,438 triangles at the highest level of detail.

We rendered the painted version in Cycles. For the wireframe the agent took the face edges and bone poses out of Blender and drew the visible edges over a shaded gray version of the suit. Same pose on the same frame, so we can take the paint off and put it back on while he’s moving.

One last thing about the loop. The idle is 240 frames at 30 frames a second. Make frame 240 match frame 0, but only use 0 through 239. I ran that twice. Since I started on frame 36, I ended on frame 35. That gives me 16 seconds and no jump when it starts over. The paper and the drawing never move.

Go back and cover up the drawing on the left. It’s a fairly ordinary idle animation.

Put the drawing back and all of a sudden there’s somebody in the suit.
