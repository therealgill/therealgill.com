---
title: "Adventures in Generating"
slug: "adventures-in-generating"
url: "/2023/04/01/adventures-in-generating/"
date: "2023-04-01T01:26:48"
author: "Matthew Gill"
description: "Real or fake? All images of me in this blog post are completely artificial."
categories:
  - "Blog"
  - "Projects"
  - "Technology"
tags:
  - "Technology"
  - "AI"
  - "Artificial Inteligence"
  - "Stable Diffusion"
  - "Deforum"
---

<!-- wp:paragraph -->
<p>Since late 2022 I have been generating social media profile images using a custom trained model based on Stable Diffusion 1.5. Almost monthly, I would create a new (sometimes themed) image to post to Facebook, Discord, and Google. The following images were generated:</p>
<!-- /wp:paragraph -->

| | | |
| :---: | :---: | :---: |
| [![AI-generated portrait 1](/images/therealgill/2023/03/313893577_10106489854092674_2631976157123245002_n.jpg)](/images/therealgill/2023/03/313893577_10106489854092674_2631976157123245002_n.jpg) | [![AI-generated portrait 2](/images/therealgill/2023/03/317066595_10106578263734044_5386493232732299796_n.jpg)](/images/therealgill/2023/03/317066595_10106578263734044_5386493232732299796_n.jpg) | [![AI-generated portrait 3](/images/therealgill/2023/03/323770689_871174490863573_4358369799981364400_n.jpg)](/images/therealgill/2023/03/323770689_871174490863573_4358369799981364400_n.jpg) |
| [![AI-generated portrait 4](/images/therealgill/2023/03/328136031_881487763066327_7067658681354797543_n.jpg)](/images/therealgill/2023/03/328136031_881487763066327_7067658681354797543_n.jpg) | [![AI-generated portrait 5](/images/therealgill/2023/03/338160647_5797484237028945_398394955533183124_n.jpg)](/images/therealgill/2023/03/338160647_5797484237028945_398394955533183124_n.jpg) |  |

<!-- wp:paragraph -->
<p>The first few were stylized, and most people that asked about them wanted to know what phone-app I used and what the 'filter' was called. The final image though... Before I explain to people that that image is not really me, and I am not really being <em>'blinded by the light'</em>, they want to know where I was, or why I am not smiling. Anyone that has played around with Stable Diffusion knows that a 'perfect' image is hard to achieve, and requires a lot of 'prompt engineering,' the term used to describe building text descriptors of the image you want generated. For every good image there are many bad ones. Stylized images are easier in a lot of ways; the uncanny valley isn't so important when you want someone to look like they are from a comic book. Still, strange artifacts can present themselves. Take a look at some of these images, and notice the duplicated limbs and features.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"align":"center","id":775,"sizeSlug":"large","linkDestination":"none","style":{"color":{"duotone":"unset"}},"className":"is-style-default"} -->
<figure class="wp-block-image aligncenter size-large is-style-default"><img src="/images/therealgill/2023/03/grid-0086-1406255382-mg_person-comic-fighting-Mike-Deodato-768x1024.jpg" alt="" class="wp-image-775"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Depending on certain poses, prompts, and configurations, I would get 'close-but-no-cigar' results...</p>
<!-- /wp:paragraph -->

<!-- wp:image {"align":"center","id":776,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image aligncenter size-large"><img src="/images/therealgill/2023/03/grid-0016-1024x683.jpg" alt="" class="wp-image-776"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>I took all of the training images (images of my dumb face so Stable Diffusion can learn what I look like) in my kitchen. Notice that in the above simple images that white cabinetry and kitchen-related things sprawl behind me... If I remember correctly, the above images were created using the second or third version of the model. I made four separate models with varying configuration settings. Below is an example of how the relationship between the different models and the CFG scale affects the result. The CFG scale stands for 'Classifier Free Guidance'. This is a value that allows Stable Diffusion to be more or less creative in generating images. For generating an image of a person from a trained model, higher CFGs may overcome bad quality training images, or results from models that were trained using fewer steps. Steps effectively equate to the amount of effort and time Stability Diffusion spends determining features of a given subject so as to build a model. For example, check out the following images:</p>
<!-- /wp:paragraph -->

| | |
| :---: | :---: |
| [![Polaroid model and CFG scale comparison](/images/therealgill/2023/03/xy_grid-0005-2582657376-polaroid-of-mg_person-1024x896.jpg)](/images/therealgill/2023/03/xy_grid-0005-2582657376-polaroid-of-mg_person-1024x896.jpg) | [![Model and CFG scale comparison](/images/therealgill/2023/03/xy_grid-0004-2582657376-mg_person-1024x896.jpg)](/images/therealgill/2023/03/xy_grid-0004-2582657376-mg_person-1024x896.jpg) |

<!-- wp:paragraph -->
<p>Generally speaking, the 'mg_person_2000_h_v1' model (my naming conventions are not great...) presents the best results at low CFG scale values. The 'mg_person_v3_1000_h' model isn't awful, but some features are a little exaggerated (in a very unflattering way...). I learned a lot by fiddling with settings, and while I eventually started to produce decent, passable realistic images, I did still make a few stylized ones too!</p>
<!-- /wp:paragraph -->

| | | |
| :---: | :---: | :---: |
| [![AI-generated portrait 1](/images/therealgill/2023/03/Profile-05-1.jpg)](/images/therealgill/2023/03/Profile-05-1.jpg) | [![AI-generated portrait 2](/images/therealgill/2023/03/Profile-02-1.jpg)](/images/therealgill/2023/03/Profile-02-1.jpg) | [![AI-generated portrait 3](/images/therealgill/2023/03/Profile-01-1.jpg)](/images/therealgill/2023/03/Profile-01-1.jpg) |
| [![AI-generated portrait 4](/images/therealgill/2023/03/Profile-45.jpg)](/images/therealgill/2023/03/Profile-45.jpg) | [![AI-generated portrait 5](/images/therealgill/2023/03/Profile-43.jpg)](/images/therealgill/2023/03/Profile-43.jpg) | [![AI-generated portrait 6](/images/therealgill/2023/03/Profile-42.jpg)](/images/therealgill/2023/03/Profile-42.jpg) |
| [![AI-generated portrait 7](/images/therealgill/2023/03/Profile-36.jpg)](/images/therealgill/2023/03/Profile-36.jpg) | [![AI-generated portrait 8](/images/therealgill/2023/03/Profile-34.jpg)](/images/therealgill/2023/03/Profile-34.jpg) | [![AI-generated portrait 9](/images/therealgill/2023/03/Profile-33.jpg)](/images/therealgill/2023/03/Profile-33.jpg) |
| [![AI-generated portrait 10](/images/therealgill/2023/03/Profile-32.jpg)](/images/therealgill/2023/03/Profile-32.jpg) | [![AI-generated portrait 11](/images/therealgill/2023/03/Profile-31.jpg)](/images/therealgill/2023/03/Profile-31.jpg) | [![AI-generated portrait 12](/images/therealgill/2023/03/Profile-30.jpg)](/images/therealgill/2023/03/Profile-30.jpg) |
| [![AI-generated portrait 13](/images/therealgill/2023/03/Profile-29.jpg)](/images/therealgill/2023/03/Profile-29.jpg) | [![AI-generated portrait 14](/images/therealgill/2023/03/Profile-28.jpg)](/images/therealgill/2023/03/Profile-28.jpg) | [![AI-generated portrait 15](/images/therealgill/2023/03/Profile-27.jpg)](/images/therealgill/2023/03/Profile-27.jpg) |
| [![AI-generated portrait 16](/images/therealgill/2023/03/Profile-26.jpg)](/images/therealgill/2023/03/Profile-26.jpg) | [![AI-generated portrait 17](/images/therealgill/2023/03/Profile-25.jpg)](/images/therealgill/2023/03/Profile-25.jpg) | [![AI-generated portrait 18](/images/therealgill/2023/03/Profile-23.jpg)](/images/therealgill/2023/03/Profile-23.jpg) |
| [![AI-generated portrait 19](/images/therealgill/2023/03/Profile-22.jpg)](/images/therealgill/2023/03/Profile-22.jpg) | [![AI-generated portrait 20](/images/therealgill/2023/03/Profile-21.jpg)](/images/therealgill/2023/03/Profile-21.jpg) | [![AI-generated portrait 21](/images/therealgill/2023/03/Profile-20.jpg)](/images/therealgill/2023/03/Profile-20.jpg) |
| [![AI-generated portrait 22](/images/therealgill/2023/03/Profile-19.jpg)](/images/therealgill/2023/03/Profile-19.jpg) | [![AI-generated portrait 23](/images/therealgill/2023/03/Profile-18.jpg)](/images/therealgill/2023/03/Profile-18.jpg) | [![AI-generated portrait 24](/images/therealgill/2023/03/Profile-17.jpg)](/images/therealgill/2023/03/Profile-17.jpg) |
| [![AI-generated portrait 25](/images/therealgill/2023/03/Profile-14.jpg)](/images/therealgill/2023/03/Profile-14.jpg) | [![AI-generated portrait 26](/images/therealgill/2023/03/Profile-13.jpg)](/images/therealgill/2023/03/Profile-13.jpg) | [![AI-generated portrait 27](/images/therealgill/2023/03/Profile-12.jpg)](/images/therealgill/2023/03/Profile-12.jpg) |
| [![AI-generated portrait 28](/images/therealgill/2023/03/Profile-11.jpg)](/images/therealgill/2023/03/Profile-11.jpg) | [![AI-generated portrait 29](/images/therealgill/2023/03/Profile-10.jpg)](/images/therealgill/2023/03/Profile-10.jpg) | [![AI-generated portrait 30](/images/therealgill/2023/03/Profile-08.jpg)](/images/therealgill/2023/03/Profile-08.jpg) |
| [![AI-generated portrait 31](/images/therealgill/2023/03/Profile-06-1.jpg)](/images/therealgill/2023/03/Profile-06-1.jpg) | [![AI-generated portrait 32](/images/therealgill/2023/03/Profile-04.jpg)](/images/therealgill/2023/03/Profile-04.jpg) |  |

| | | |
| :---: | :---: | :---: |
| [![AI-generated portrait 1](/images/therealgill/2023/03/grid-0005-910x1024.jpg)](/images/therealgill/2023/03/grid-0005-910x1024.jpg) | [![AI-generated portrait 2](/images/therealgill/2023/03/grid-0002-683x1024.jpg)](/images/therealgill/2023/03/grid-0002-683x1024.jpg) | [![AI-generated portrait 3](/images/therealgill/2023/03/grid-0060-1024x1024.jpg)](/images/therealgill/2023/03/grid-0060-1024x1024.jpg) |
| [![AI-generated portrait 4](/images/therealgill/2023/03/grid-0106-3149476978-High-quality-portrait-photo-of-mg_person-person-businessman-dressed-in-a-suit-and-tie-photography-4k-f1.2-bokeh-85mm-lens-s-1024x768.jpg)](/images/therealgill/2023/03/grid-0106-3149476978-High-quality-portrait-photo-of-mg_person-person-businessman-dressed-in-a-suit-and-tie-photography-4k-f1.2-bokeh-85mm-lens-s-1024x768.jpg) |  |  |

<!-- wp:paragraph -->
<p>So, what's next? Video. I was playing around with Deforum, and was able to generate some decent videos (though I cannot find them). I did find some of the image-to-video examples I made. Effectively, from a recorded driver video, animate a still image:</p>
<!-- /wp:paragraph -->

<!-- wp:group {"layout":{"type":"constrained"}} -->
<div class="wp-block-group"><!-- wp:video {"autoplay":true,"id":914,"loop":true,"preload":"auto"} -->
<figure class="wp-block-video"><video autoplay controls loop preload="auto" src="/images/therealgill/2023/03/Untitled.mp4" playsinline></video></figure>
<!-- /wp:video --></div>
<!-- /wp:group -->

<!-- wp:paragraph -->
<p> </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I may make some videos on my process, but a quick Google search can get you started if you want to do this too. I run all of this on my GPU locally, but you can use Collab notebooks if your GPU doesn't meet the requirements.</p>
<!-- /wp:paragraph -->
