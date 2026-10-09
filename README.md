# gretaallwyn.github.io

Portfolio of Greta Allwyn, React Native Developer - Full Stack

## Scripture Memory Stars case study

A dedicated case-study page is available at `scripture-memory-stars.html` and is linked from the Scripture Memory Stars project card.

### Add the project YouTube video

When the demo is uploaded to YouTube, replace the disabled placeholder links (`class="smsVideoLink"`) with the final YouTube URL.

For an embedded player, replace the placeholder block in `scripture-memory-stars.html` under the `#video` section with:

```html
<div class="videoShell">
  <iframe
    src="https://www.youtube.com/embed/YOUR_VIDEO_ID"
    title="Scripture Memory Stars project demo"
    loading="lazy"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
  </iframe>
</div>
```

Then change each disabled video link to the final YouTube URL and remove `aria-disabled="true"`.
