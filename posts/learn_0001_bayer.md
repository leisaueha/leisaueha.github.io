---
title: "Learn Processing #1: Raw to JPG"
date: 2026-12-17
description: Learning about basic raw -> jpg
tags:
    - postprocessing
    - photography
---
# Learn Processing #1: Raw to JPG
Of course this post is way oversimplified and just my noob understanding, might be incorrect. Code and pics [here](https://github.com/leisaueha/stuff/tree/main/lesson_0001_bayer).

---

As I'm reading this [great tutorial from Cambridge in Colour on camera sensors](https://www.cambridgeincolour.com/tutorials/camera-sensors.htm), I couldn't help but want to check it for myself.

I got this photo of my man The Navy Hero Koby:

![koby](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/DSC_1225.JPG?raw=true)

The photo was taken with a Nikon Z5. I took the raw file (.NEF), then with Codex's help, learned step by step about the process of converting from raw to jpg. The horribly stripped-down version of it is like this: read raw data into an array → subtract black level and normalize → demosaic → adjust the white balance → convert to linear sRGB → adjust brightness. We skip the usual sRGB display encoding here, so this is still a demonstration rather than a complete RAW-to-JPG pipeline.

You see, a Bayer camera sensor is a grid of cells. Each cell is a photosite. Think of it as a bucket to "collect" photons. But if we allow all kinds of light going into a bucket, we can't tell the color, because it'll become one numerical value. We instead put filters on top of each bucket, letting through a range of wavelengths associated with red, green, or blue. The filters overlap; they don't each capture just one exact wavelength. And there are twice as many green buckets as red or blue, which helps capture brightness detail because human eye is more sensitive to green. These r/g/b buckets are placed in a repeating pattern so that later on, at every position, we can assume the nearby r/g/b values are approximately those for r/g/b at that position.

Using rawpy, we can load up the .NEF file, get its raw data, then convert it to an RGB in which at each cell, we only keep the corresponding R/G/B values. This way we can see the photo before demosaic-ing. But before we view it, we need to rescale data by black and white levels. What are black and white levels? Black level is the baseline offset in the sensor readout: even with no light going in, the recorded number usually isn't zero. It can differ between channels, and noise can put individual samples below it. White level is the numerical saturation threshold. It's the maximum usable sensor response, not necessarily the brightest value actually recorded in this photo. These calibration values depend on the camera and recording settings, and IIUC only ISO affects this, shutter and aperture only changes how much light goes through, not these limits. Normalizing is simply: `data = (data - black_level) / (white_level - black_level)`. We convert to float first, use the appropriate levels for each channel, and clip to 0–1. After that, we can view the mosaic:

![mosaic](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_0_mosaic.jpg?raw=true)

If we zoom in, we can see that pattern:

![mosaic_zoom](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_0_mosaic_zoom.jpg?raw=true)

Now the first step is to demosaic, i.e. turn the single-color measurements into RGB pixels. Of course the algorithms used in real life are more sophisticated, but we'll do a simple version. We sweep over non-overlapping 2x2 blocks. At each block, we have 2 greens and 1 red, 1 blue. We keep the red and blue values, average the two greens, and make one RGB pixel from that block. So this version halves both the width and height, instead of estimating a full RGB value at every original photosite. To keep the full resolution, we need a different demosaicing method, often using overlapping neighborhoods to estimate the missing colors at each photosite. Anyway, doing our naive way gives us this:


![demosaic](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_1_demosaic_2x2.jpg?raw=true)

If we zoom in, we see the pattern has changed:

![demosaic_zoom](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_1_demosaic_zoom.jpg?raw=true)


Now the next step is adjusting white balance. What's white balance? My noob understanding is this: a color that's supposed to be neutral should have approximately r==g==b in the final standard RGB image. So how's it done? I honestly don't know the camera's exact algorithm. I shoot with auto-WB, so the camera estimates the lighting from the scene and records scaling gains in the RAW metadata. Recall that our mosaic has 2 greens, 1 red, and 1 blue per block, often arranged like [[r, g], [g, b]]. The camera records one set of channel gains for the whole image, commonly represented by four values for R, G, B, and a second green. Those values aren't necessarily stored in the order of the cells in the block, and the two green gains are usually equal. We can multiply each black-corrected sample by its corresponding gain before demosaicing. In this script, we demosaic first, then multiply the RGB channels by their gains, averaging the two green gains. When both green gains are equal, these approaches are equivalent for our simple block method, as long as we don't clip in between. Doing so, we get this:

![WB](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_2_white_balance.jpg?raw=true)

Much better! The next step is to convert to linear sRGB. The data we're seeing here is still in the camera color space while for our electronic devices, we're typically viewing in a different color space. See more about color spaces in [this tutorial by cambridgecolour](https://www.cambridgeincolour.com/tutorials/color-spaces.htm). So what we do next is to convert it into linear sRGB via a camera-specific matrix multiplication. The result is still floating point; sRGB does not automatically mean integers from 0 to 255. We also haven't applied the sRGB display transfer function yet:

![sRGB](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_3_to_sRGB.jpg?raw=true)

We can see the difference in color, like that pink hair of Koby is pinker now lol. But it's still very dark. One big reason is that we're saving linear values directly, while normal viewers expect display-encoded values. A complete pipeline would also apply a display transfer function, but here we're experimenting with simple brightness adjustments instead. IIUC, viewing/editing software also makes some educated guesses about exposure and tone curves. Here we do something super simple: find the lowest and highest channel values across the whole image, then rescale via `data = (data-low)/(high-low)`. This changes both brightness and contrast. It maps the lowest channel value to 0 and the highest to 1; it doesn't force an entire pixel to become neutral white or black. We use one shared low/high pair for R/G/B, rather than scaling each channel independently. The JPEG export later quantizes the values to 0–255. And here's the result:

![adjusted](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_4_adjust_brightness.jpg?raw=true)

Much better, but it's still dark. Let's do the midpoint lifting. Think of a graph with input brightness on the x-axis and output brightness on the y-axis. Doing nothing is the straight line $y=x$; this is a tone curve, not a histogram. Now say we want to raise the midpoint by $L$ while keeping black and white fixed. We add a quadratic bump: $y=x + kx(1-x)$. At $x=0$ it's still $y=0$, and at $x=1$ it's still $y=1$. The added bump is largest at the midpoint; the whole curve isn't. To raise the midpoint by $L$, we have:

$$
L + 0.5 = 0.5 + k * 0.5 * 0.5
$$

Meaning $k=4L$, so the equation becomes $y=x + 4Lx(1-x)$. Here we use $L=0.3$, so 0.5 maps to 0.8. To apply it, we take each pixel's maximum RGB channel as $x$, calculate the new brightness $y$, then multiply all three channels by the same gain $y/x$. This preserves their ratios rather than curving each channel independently. At zero, we leave the pixel black to avoid dividing by zero. This is still a custom tone adjustment, not the standard sRGB display encoding. Doing so gives us:

![adjusted_2](https://github.com/leisaueha/stuff/blob/main/lesson_0001_bayer/step_5_lift_midtones.jpg?raw=true)

Nice!

