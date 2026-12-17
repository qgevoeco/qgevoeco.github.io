---
layout: article
title: "How to create a draft for a news item"
categories: news
date: 2023-03-23T12:00:00
modified:
comments: true
tags: [sample, test, draft]
excerpt: "A template for starting a draft, before publishing"
---




[AU News story](https://wire.auburn.edu/content/cosam/2026/04/041200-logan-havard-evolutionary-biology-research.php)




To preview the site with drafts on a localhost, run `bundle exec jekyll serve --drafts` with the `--drafts` switch.


Here are some examples of what images in a News post might look like. If you want to display two or three images next to each other responsively use `figure` with the appropriate `class`. Each instance of `figure` is auto-numbered and displayed in the caption.


## Markdown images

An image located at another location on the internet
![sample image](https://placehold.it/900x450.gif "placeholder")

An image located within this site
![sample image 2](/images/bio-photo.jpg "local file placeholder")

An image that is a link
[![sample image](https://placehold.it/900x450.gif)](https://placehold.it "A simple image placeholder service.")

## Figure tag (for images or video)

### One

<figure>
	<a href="https://placehold.it/900x450.gif"><img src="https://placehold.it/900x450.gif"></a>
	<figcaption>Image caption.</figcaption>
</figure>

### Two in a row

Apply the `half` class like so to display two images side by side that share the same caption.

```html
<figure class="half">
	<img src="{{ site.url }}/images/image-filename-1.jpg">
	<img src="{{ site.url }}/images/image-filename-2.jpg">
	<figcaption>Caption describing these two images.</figcaption>
</figure>
```

And you'll get something that looks like this:

<figure class="half">
	<a href="https://placehold.it/1200x600.gif"><img src="https://placehold.it/900x450.gif"></a>
	<a href="https://placehold.it/1200x600.gif"><img src="https://placehold.it/900x450.gif"></a>
	<figcaption>Two images.</figcaption>
</figure>

### Three in a row

Apply the `third` class like so to display three images side by side that share the same caption.

```html
<figure class="third">
	<img src="{{ site.url }}/images/image-filename-1.jpg">
	<img src="{{ site.url }}/images/image-filename-2.jpg">
	<img src="{{ site.url }}/images/image-filename-3.jpg">
	<figcaption>Caption describing these three images.</figcaption>
</figure>
```

And you'll get something that looks like this:

<figure class="third">
	<img src="https://placehold.it/900x450.gif">
	<img src="https://placehold.it/900x450.gif">
	<img src="https://placehold.it/900x450.gif">
	<figcaption>Three images.</figcaption>
</figure>


### Images that link to a larger version of the image

<figure class="third">
	<a href="https://placehold.it/1200x600.gif"><img src="https://placehold.it/900x450.gif"></a>
	<a href="https://placehold.it/1200x600.gif"><img src="https://placehold.it/900x450.gif"></a>
	<a href="https://placehold.it/1200x600.gif"><img src="https://placehold.it/900x450.gif"></a>
	<figcaption>Three linked images.</figcaption>
</figure>


## Figure tag with Jekyll-picture-tag


<figure class="half">
  <img
    src="{% picture direct bio-photo.jpg %}"
    alt="local file placeholder">
  <img
    src="{% picture direct bio-photo.jpg %}"
    alt="local file placeholder">
</figure>


```html
<figure class="half">
	<img src="{{ site.url }}{% picture direct bio-photo.jpg %}">
	<img src="{{ site.url }}{% picture direct bio-photo.jpg %}">
</figure>
```

