---
title: "Nano Banana 3: Edit One Part of an Image Without Changing the Rest"
slug: nano-banana-3-image-layers
description: "Nano Banana 3 lets you edit one part of an image and leave the rest alone. I build a thumbnail in layers by hand, automate it, and turn layers into websites."
author: "Dan Vega"
tags:
  - AI
  - YouTube
keywords:
  - nano banana 3
  - nano banana 3 image layers
  - edit part of an image with ai
  - ai youtube thumbnail
  - google ai studio nano banana 3
  - nano banana 3 api claude code
  - spatial website layers
date: 2026-12-10T09:00:00.000Z
published: true
cover: nano-banana-3-image-layers.png
video: https://www.youtube.com/embed/WP0mTztX9lI
---

<!-- Dan: keywords are my best guess, not research. Run blog-seo-optimize once the prose is settled. -->

Have you ever asked an image generator to fix one small thing and gotten a whole new image back?

That's been my biggest problem with these tools. I use them for a lot of creative work, like thumbnails for my videos. I can get something that looks pretty good. Then the text is a little off, or the lighting is wrong, and I ask it to fix that one thing. It regenerates the whole image, and now other parts are broken.

Nano Banana 3 fixes that. In this post I'll cover what's in the release, build a YouTube thumbnail in layers by hand in Google AI Studio, automate the same process with Claude Code, and show what you can build once your images come apart into layers.

## What's New in Nano Banana 3

Google's [release post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) calls Nano Banana 3 its best and most precise image model yet. The headline feature is simple. You pick any object in an image and edit it, and the rest of the scene stays intact.

It also brings transparent backgrounds, more consistent characters, and edits that hold up over many turns.
<!-- Dan: the transcript heard "more concise characters" when you read the release post. I wrote "consistent". Please check it against Google's post. -->
I haven't had it long, but from what I've seen so far, that description is accurate.

The big idea is that you can isolate anything with a tap or a prompt. Change the color of one object. Move something to the other side of the frame. Swap the font on a sign. You don't regenerate the whole image to make that one change. That is the key.

The release post has a lot of good examples, so it's worth a look.

## Getting Started in Gemini and AI Studio

There are two places to try it.

If you have a Gemini account, go to [gemini.google.com](https://gemini.google.com/) and you'll see Nano Banana 3 there. The Images page has a new landing page. You can start from an idea or a photo, or pick one of the example styles, add your own photos, and give it a prompt.

I usually work in [Google AI Studio](https://aistudio.google.com/) instead. It's Google's playground for trying models, and it gives you more control. In the run settings you can:

- pick the Nano Banana model
- set the output format to images and text
- set the aspect ratio
- pick the resolution (2K is fine for a thumbnail)
- turn on transparent backgrounds

One tip from experience: set the aspect ratio to 16:9 before you start a thumbnail. I left it on 9:16 the first time and had to redo a step.

## Build a Thumbnail by Hand, One Layer at a Time

To test it, I made a thumbnail for this video from a still of myself. I took it one step at a time. Each step creates one piece, so I can change that piece later without touching the others.

### Step 1: Pull the Subject Out

First, I asked it to cut me out of the photo:

> Isolate the person in this photo. Remove everything else. Keep my face, expression, hands, and clothes exactly as they are. Don't redraw me.

macOS can already copy the subject out of a photo. But here I wanted every piece made in the same place, so I could keep working with them.

That last line matters. A lot of times when a model redraws me, it gets small things wrong, and it stops looking like me. Telling it not to redraw me keeps my face my face.

### Step 2: Make the Background

Next, the backdrop:

> Create a 16:9 YouTube thumbnail background, a bright seamless banana yellow.

My real prompt had more detail than that, but you can keep yours as short as you like. You can also use your favorite Large Language Model (LLM) to help you write these prompts.

### Step 3: Put Me in the Scene

Then I asked it to place the cutout into the backdrop, with the same rule:

> Keep his face, expression, and clothes exactly how they are. Do not redraw him.

I stay separate from the backdrop. That's what makes the next steps possible.

### Step 4: Add the Text

Then the title text, behind me:

> Add the words Nano Banana 3 in huge, heavy, condensed near-black letters across the top half of the image.

It wasn't perfect. I'd tweak a few things. But if I don't like the text, I can pull just the text out and try something else. In the past, that one change meant regenerating the entire image.

### Step 5: Split It Into Layers

Finally, I asked for the layers:

> Split this image into four separate full-canvas, pixel-registered layers.

I also told it which layers I wanted. What came back was the background, the image, the text, and me, each on its own canvas.

With those assets, I can customize the thumbnail however I want. I can also take them somewhere else. If I wanted to animate this thumbnail, I now have the separate pieces to do it.

<!-- Dan: want to paste the full prompts you used here, or a screenshot of the four layers from AI Studio? The video only reads parts of the prompts. -->

## Automate It With Claude Code

Doing this by hand works, but it's a lot of prompting back and forth. The next step is to hand the process to a coding agent.

You'll need an API key from AI Studio first. Then ask your coding agent, whether that's Claude Code or Codex, how to hook up the Gemini API to work with Nano Banana 3. It will walk you through it.

I put the same photo I used in AI Studio in a folder and gave Claude Code a prompt for the thumbnail. I asked it to build a layered scene: backdrop, text, and a cutout of me, each as its own layer. While it worked, it checked that the cutout of me was clean. It was pretty good. It could use a little more work.

Off screen, it was writing out a whole folder for the project: the layers, the source images, and the tools it used. That means I can take those pieces and reuse them later.

The final image had a yellow and pink background with the text "Split any photo" and Nano Banana 3. I'd probably make the text a little bolder before I used it. But I love how it shows the different layers.

<!-- Dan: is the folder or the script Claude Code wrote worth sharing as a repo? A link here would make this section much easier to follow. -->

### When the Agent Is Worth It

A heads up on time. This run took a while. My internet dropped partway through, and my prompt asked for a lot more than one image, since I wanted every layer split out. If you just want a single image, it won't take this long.

The payoff is iteration. You can ask for three or four versions at once, pick one, and refine it.

My other tip is dictation. I use a microphone for this, because I don't want to sit and type back and forth. When an image comes back, I just talk: "I don't like the lighting on this. Move me to the left side instead of the right." That makes the back and forth much faster.

## Turn Layers Into Spatial Websites

Once I had that layered approach, I started thinking about websites. This isn't an original idea. I've seen other sites with spatial effects like this. But if you can split an image into layers, you can build some really cool pages with it.

Here's the idea in one sentence: every spatial page is a stack of flat pictures.

Take one of my examples, a creator portfolio page that shows me on a conference stage. Pull it apart and you get these layers:

- the audience seats
- the stage lights
- me, from a conference talk
- my name
- the truss
- the back wall, screen, and floor

When you move your mouse, the lights and the stage move. When you scroll, the layers move apart. It's not perfect yet, but because every piece is separate, you get effects you can't get from one flat image.

I've already used this on [danvega.dev/courses](/courses). The course thumbnails have a background effect, and my head sits over the edge of the thumbnail for a small 3D look.

<!-- Dan: should this section show how a spatial page is built (the HTML and CSS or JS for the layers)? Nothing in the video covers the code, so I left it out. -->

## Parallax and Product Demos

A few more examples I built.

**A coffee website.** The hero says "grown above the clouds." Move the mouse and the layers shift. Scroll, and it zooms in, brings in another image, and then some text. If I wanted to change the bag of coffee to a red bag with a different logo, I could do that in AI Studio or Claude Code without touching the rest of the scene.

**A keyboard product demo.** As you scroll into the product, it comes apart into its pieces. You get an exploded view of everything that goes into the keyboard.

**VegaCon.** In my [Spring Boot 4 crash course](/blog/spring-boot-4-crash-course), I built a website for a fictional conference called VegaCon. This is the next step for it. There's a big screen up top and the audience moves back and forth. As you scroll, the audience pulls away, the page zooms in on the big screen, and text comes up.

## Where This Leaves Me

My problem with image generators was never that they made bad images. They made cool images. The problem was iterating. Every time I asked for a change, I had to regenerate the whole image, and I didn't get the result I wanted.

I'd been a bit stuck. I still use these tools to help with thumbnails, but I didn't know what else to do with them. Editing one layer at a time changes that for me. I'm just getting started.

If you want to try it, start in AI Studio with one photo of yourself. Cut yourself out, make a background, add text, and split it into layers. Then change only the text and see if everything else holds.

Happy Coding
