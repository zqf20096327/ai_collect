<p align="center"><a href="https://youtu.be/_eY6uIqYdIQ"><img src="media/thumbnails/ThumbnailMore.png" width="100%" alt="Watch the video on YouTube: Callout Studio for Obsidian, surrounded by callouts in their own colors"></a></p>

# How I made this video

Hi everyone 👋🏼

I'm [Niv](https://github.com/Niv20), a third-year computer science student.

A few months ago I made [Callout Studio](https://github.com/Callout-Studio/obsidian), a plugin for Obsidian. For a long time I wanted to make one of those cool motion graphics videos for it.

So I started watching YouTube videos about it, and fell straight into tutorial hell. I had a long list of special repos that can make crazy animations, and tons of skills I saved for later. 

A few weeks ago I decided to stop collecting and just try, without really knowing what I was doing, and this is what came out:

<p align="center"><a href="https://youtu.be/_eY6uIqYdIQ"><img src="https://img.shields.io/badge/Watch_on_YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube"></a></p>

Some people in the comments asked how I made it, so I wrote down what I did and what I learned on the way.

I'm not an expert. This was my first motion graphics video, so there may well be better ways to do some of the things here. This is just what worked for me, and I hope it helps you too.

> [!NOTE]
> Whenever I write "the AI" here, I mean Claude Opus 5.6. That's the one I worked with, but nothing in the process is special to Claude, so you can use any AI you like.

<details>
<summary><b>TL;DR</b></summary>

Here are all the tools I used:

| Part          | What I used                                |
| ------------- | ------------------------------------------ |
| Picture       | [Remotion](https://remotion.dev)           |
| Voice         | [ElevenLabs](https://elevenlabs.io)        |
| Music         | [PremiumBeat](https://www.premiumbeat.com) |
| Sound effects | [Ocular Sounds](https://ocularsounds.com)  |
| Edit          | Final Cut Pro                              |

</details>

## 0. Get inspired

The first step, maybe even before you really start, is to find videos you like.

I watched a lot of motion graphics videos on YouTube. These two were my favorites:

- [Introducing Claude Whiteboards, Sheets, and Data](https://youtu.be/YewAJPawE7I)
- [Introducing Explore](https://youtu.be/fUFePz0A2bs)

I gave them to the AI and asked it to go over them frame by frame and write down everything it sees: how things come in, how long each move takes, how big the text is, what happens at every cut.

What it wrote is in [docs/research](docs/research/): 
- [videos.txt](docs/research/videos.txt) describes the two videos second by second. 
- [style.md](docs/research/style.md) has sizes, colors and movements that it measured from another video of this kind.

I know there are plenty of design and styling skills out there, but I didn't actually use any of them. I just gathered videos and saved the chat's notes on them so it had them in context when I started working.

## 1. Pick the music

I started with the music. I think that's a good place to start, because the music sets the mood and the pace of everything else.

I have a subscription to [PremiumBeat](https://www.premiumbeat.com), so I searched there for a long time. In the end I chose ["Plucky Party"](https://www.premiumbeat.com/royalty-free-tracks/plucky-party) by Liam Mansfield.

Two things I really liked about the site:

- You can download the stems, which means a separate file for every instrument. In some parts of the video I muted a few instruments, because it felt too busy.
- You can download loops, and use them to make the song as long as you need.

**This is not sponsored**, of course. I'm sure other sites do the same. This is just the one I used.

## 2. Write the voiceover

I took the list of everything I wanted to show and sorted it from the most important to the least important. Then I split the music from step 1 into parts, and for each part I only thought about what should be on the screen. No small details yet.

Start thinking in shots now. It keeps things organized, and later you can build, fix and render every shot on its own.

At first I just gave the AI my list of features and asked for a script. It wasn't very good.

What helped was giving it examples. I really like the way Apple tells a story in [this video](https://youtu.be/mHXELsEResE), so I copied its transcript from YouTube. I did the same with a few more videos that had a style and a tone I liked.

Then I gave the AI three things together:

1. the transcripts I liked
2. the list of things I wanted to talk about
3. the music

The music matters here. Without it, the AI doesn't know how much time each sentence has. You get text that is too long and then it feels crowded, or text that is too short and then there is an awkward silence.

You can ask for something like this:

```
Here are a few transcripts. I like how they tell a story. Here is my
list of features, and here is the music. Write a voiceover for my video
in the same style. Split it into shots, and make sure every sentence
fits the time of its shot.
```

And expect to rewrite it. Here are a few lines from the first version next to the final ones:

| First version                                                     | Final version                                                                           |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| So you take notes.                                                | So you use Obsidian.                                                                    |
| Rounder corners everywhere? Done. Just one in pink? Add one word. | Change the design once, and every callout follows. For just one, change the metadata.   |
| So go ahead. Make every note a little more you.                   | So go ahead. Add some color, add some character, and make every note a little more you. |

If you want to see the files I worked with, they're all in [docs/voiceover](docs/voiceover/):

- [music-beats.json](docs/voiceover/music-beats.json): the AI measured the song and wrote down the time of every beat
- [script.txt](docs/voiceover/script.txt): the final text, with the time each shot starts
- [script-with-times.txt](docs/voiceover/script-with-times.txt): how long each shot is, and how long the voice talks in it

For the voice itself I used [ElevenLabs](https://elevenlabs.io), with a voice called [Marlowe](https://elevenlabs.io/voices/bw7U2BkuPkNT7YOsif4t). Again, not sponsored. Many sites do this, so use whatever you like.

> [!NOTE]
> **Looking back:** I don't really understand YouTube, and I had never made content before. In my video I only start talking about the plugin itself after 25 seconds. Everything before that is build-up. Maybe that's fine, but I feel it's a bit too long and the hook is weak. I don't know. Ask an AI, or look for a skill about how to open a YouTube video.

## 3. Draw a storyboard that follows the music

Once every shot had its words, I asked the AI to plan what you see in each one. The plan doesn't have to look good. Boxes and arrows are enough. This is an example of what I mean, with the first six shots of the video:

<p align="center"><img src="media/readme/storyboard-example.svg" width="100%" alt="An abstract storyboard of six shots, made of simple shapes, with red arrows that show what moves"></p>

Honestly, I came into this a bit skeptical. I thought the AI would just plan boring shots, but I was really surprised by how good it was (maybe because of the preparation I did in step 0, with examples I like). Still, it wasn't perfect, and I had some notes on the plan. For example, it was really important to me that the transitions between shots felt smooth and made sense, not just random.

By the end of this step you should have a list of shots, with what you hear and what you see in each one. Here are mine:

- [The first version](docs/shots/first-version.md): the 22 shots I started with
- [The final version](docs/shots/final-version.md): the 19 shots in the video, after all the changes I made later

## 4. Prepare the assets

In the next step all the animation is made with code, so you need good assets to start from. Assets are everything you see in the video: the screens of your app, your logo, icons, pictures. If a screenshot is blurry, it will look bad when the camera zooms in.

An SVG is a picture made of shapes and not of pixels. It stays sharp at any zoom, and every part of it can move on its own. For most videos this should be enough. How you get them depends on your project:

- **You have the code** of your app, site or plugin: ask the AI to write a script that opens every screen and saves it as an SVG.
- **You don't have the code:** take screenshots of all the screens you need and ask the AI to rebuild them as SVGs. Then check them carefully against the originals.

I have the code of my plugin, so I started with the first way. A script opened the plugin's real windows on an empty page and saved each one. Every button, icon and line of text is its own group, so it can be edited or moved separately.

This is one part of them. All 80 screens are in [docs/assets/ui-light-SVG](docs/assets/ui-light-SVG/), and some of them also as pictures in [docs/assets/ui-light-PNG](docs/assets/ui-light-PNG/).

<p align="center"><img src="docs/assets/ui-light-PNG/sheet-3.png" width="100%" alt="Many windows of the plugin, each drawn as an SVG"></p>

The SVGs looked good, but they are still just pictures. I wanted the text to be really typed, with a caret that blinks when the typing stops. My first attempts to animate something like that were hard and exhausting.

So the AI told me that in my specific case, there was a better way. Obsidian is built like a website, from HTML and CSS, so I could use the real thing:

1. The AI started a separate copy of Obsidian, with its own settings and a small vault of made-up notes.
2. Scripts opened every window I needed and saved the page itself, its HTML and CSS, and not a picture of it.
3. For typing, they saved the page again after every key.

The video draws those saved pages, so everything looks like the real app and still stays sharp at any zoom.

In [docs/assets/reference-real-obsidian](docs/assets/reference-real-obsidian/) you can see 90 screenshots of that Obsidian. I used them to check that the video looks like the real app. The vault with the notes is there too, in [film-vault.zip](docs/assets/reference-real-obsidian/film-vault.zip). To see the callouts in it, install Callout Studio :)

Which method is right for you? If your project is a website, or an app that is built like one, you can probably save the real pages too. For anything else, like most phone apps, stay with SVGs. If you're not sure, ask the AI:

```
Here is my project, and here is my list of shots. Tell me which screens
and pictures I need for each shot, and what is the best way to get them:
saving the real pages, SVGs, or screenshots. They have to stay sharp
when the camera zooms in. Explain your choice before you start.
```

## 5. Build it in Remotion!

[Remotion](https://remotion.dev) lets you make a video with code. You write what every frame looks like, and it turns the frames into a video file. I didn't write the code myself. The AI did, and I watched, sent notes, and watched again.

A few things that helped:

**Install the Remotion skills.** They teach the AI how to work with Remotion. Tell your AI to install them and it will know what to do, or run this yourself ([more about it here](https://www.remotion.dev/docs/ai/skills)):

```bash
npx skills add remotion-dev/skills
```

**Split everything into shots.** One file for each shot, and render each shot on its own. If the whole video is one piece, every tiny change makes your computer render all of it again.

**Ask to see frames while it works.** A single frame takes seconds, a full render takes minutes. It's much better to find out early that something is in the wrong place.

**Write down how it should look.** I kept one file with the rules and with the plan for every shot, so the AI didn't have to guess: [docs/DIRECTION.md](docs/DIRECTION.md).

These are some frames from the final video:

<p>
<img src="media/readme/notes.png" width="49%" alt="The notes of the opening, on the desktop and on a phone">
<img src="media/readme/quick-insert.png" width="49%" alt="The quick insert window with callouts in their own colors">
<img src="media/readme/new-callout.png" width="49%" alt="A new callout comes alive">
<img src="media/readme/icons.png" width="49%" alt="The icon libraries">
<img src="media/readme/dark-mode.png" width="49%" alt="A lens shows the callouts in dark mode">
<img src="media/readme/headings.png" width="49%" alt="Headings as callouts, with the outline">
<img src="media/readme/sites.png" width="49%" alt="The same callouts on a published site">
<img src="media/readme/languages.png" width="49%" alt="A wall of languages">
</p>

**Don't give up on it!** It will not look like this on the first try. I left one of my earlier versions here so you can see it and be horrified. The text shakes, and things don't move in a natural way. So I asked again. You really have to talk to it.

- [The whole earlier version](media/first-version/draft-with-music.mp4)
- [The same version, shot by shot](media/first-version/shots/)

(GitHub doesn't play videos, so download them to your computer to watch.)

After that I went over the video shot by shot and sent notes, a few times. If you're curious, [docs/HISTORY.md](docs/HISTORY.md) shows what I asked for in each round and what changed.

> [!NOTE]
> **Looking back:** I was afraid to make big changes to the plan. I started with 22 shots and really didn't want to touch them. That was a mistake. Be flexible. Sometimes you only see that something doesn't work once it moves.
>
> In the end there were 19 shots. I dropped one (13), and I joined others into one shot (like 7 and 8, which are now shot 6).
>
> Why join them? In my video every shot flows into the next one. If a transition isn't smooth, ask the AI to work on it again. If it keeps failing, which happened to me twice, tell it to put both shots in one file. That makes the transition much easier. For example, a paper plane flies from shot 7 to shot 8. At first it flew, stopped at the end of 7, and started again in 8. A plane that stops in the middle of the air looks weird, So I joined the two shots.

After all these rounds I got to a final version I can live with.

Want to run the code of the final version on your computer? Everything you need is in [remotion/README.md](remotion/README.md).

## 6. Add sound effects

At first I didn't take this part seriously, but it matters! It adds so much.

I used two packs from [Ocular Sounds](https://ocularsounds.com): [Candy](https://ocularsounds.com/products/candy) and [Vector](https://ocularsounds.com/products/vector). Not sponsored either. I looked around a bit, these had a nice discount, and they sound good.

I was afraid I would have to place every effect by hand. Luckily these are crazy times, and the AI helped with this too. It already knew what the final video looks like, so it went over it frame by frame and wrote down which sound should be where. I edit in Final Cut Pro, so it made an XML file with all the effects and put it into my project. That saved me hours of placing 531 sound effects on the timeline 😅

<p align="center"><img src="media/readme/final-cut-timeline.png" width="100%" alt="The project in Final Cut Pro: the shots on top, then the voice, the instruments of the music, and the sound effects sorted by type"></p>

Don't let this picture scare you. Final Cut Pro is professional software, but I didn't use even one percent of what it can do. I could have done the same thing in any free video editor. I do recommend looking for one that the AI can control in some way, because it will save you time.

One thing I'm happy I did: I asked it to sort the effects by type, like clicks, typing and whooshes. This way it's easy to see what belongs to what, and to delete what you don't like.

> [!NOTE]
> **Looking back:** At first I told the AI to go wild with the effects. It really did, and it added way too many. Now I think it's better to do the opposite: ask for just a few, and then ask for more each time. To be honest, I still don't know if I have too many or too few.

## 7. Mix the sound

This is how much I turned each one down:

| Sound | Volume |
| --- | --- |
| Voice | -2 dB |
| Music | -24 dB |
| Sound effects | -33 dB |

These numbers worked for my files. Yours will be different, because every song and every effect starts at a different volume. If you want to understand it better, [this guide from Descript](https://www.descript.com/blog/article/how-to-set-the-perfect-audio-levels-for-video) explains audio levels for video. There is also [a simple rule from the W3C](https://www.w3.org/WAI/WCAG21/Techniques/general/G56.html): keep the background at least 20 dB quieter than the voice, so everyone can follow what you say.

Listen with headphones, and then listen again without them, on your phone. My first mix sounded good in headphones and bad everywhere else.

And that's it!

If you made something, or you just want to write to me, feel free: [anivbniv@gmail.com](mailto:anivbniv@gmail.com)

