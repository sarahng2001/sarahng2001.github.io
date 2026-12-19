# Sara's blog

A simple Jekyll blog that GitHub Pages builds by itself. No install needed.

## Add a new post

1. Open the `_posts` folder.
2. Make a new file named `YEAR-MONTH-DAY-short-title.md`, for example `2027-01-05-my-trip-to-cappadocia.md`.
3. Start the file with this block, then write your post in Markdown under it:

```
---
layout: post
title: "My trip to Cappadocia"
categories: [travel]
image: /assets/images/cappadocia.jpg   # optional cover photo
---
```

`categories` can be `projects`, `experiences` or `travel`. The post then shows on the home page and on that section's page.

4. Commit the file. The site updates in a minute or two.

## Add photos

Put pictures in `assets/images/` and use them in a post like this:

```
![Hot air balloons at sunrise](/assets/images/balloons.jpg)
```

## Add your photo

Put a square photo in `assets/images/`, for example `avatar.jpg`, then set `avatar: /assets/images/avatar-lake-2.jpg` in `_config.yml`.

## Add or change projects

Edit `_data/projects.yml`. Each project has a title, summary, tags and an optional GitHub link. `featured: true` also shows it on the home page.

## Change the site text, links or colors

- Name, hero text and links: `_config.yml`
- Skills list on the About page: `_data/skills.yml`
- Colors and fonts: `assets/css/style.css` (the top of the file)
- About page: `about.md`
