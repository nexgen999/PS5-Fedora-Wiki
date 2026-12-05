---
title: Writing a page
order: 4
---

This page shows how to add an image, a video and a download button. It also
serves as a test page for the wiki extensions.

## Images

An image is written as usual in Markdown. Every image can be zoomed into by
clicking it, and the alt text is used as the caption.

```markdown
![Wiki screenshot](assets/img/exemple-capture.png)
```

![Wiki screenshot](assets/img/exemple-capture.png)

!!! tip "Image paths"
    Images live in `docs/assets/img/` and are always referenced **from the root
    of `docs/`**: `assets/img/my-image.png`. MkDocs rewrites the path for the
    page depth, translated versions included.

## Videos

A YouTube or Vimeo video is embedded with the `type:video` marker:

```markdown
![type:video](https://www.youtube.com/embed/aqz-KE-bpKQ)
```

![type:video](https://www.youtube.com/embed/aqz-KE-bpKQ)

For a video hosted in a GitHub release (an `.mp4` file), plain HTML works:

```html
<video controls src="https://github.com/user/repo/releases/download/v1.0/demo.mp4"></video>
```

## Download button

```html
<a class="fedora-button" href="https://github.com/nexgen999/PS5-Fedora_Desktop-Edition/releases/latest">
  Download the latest version
</a>
```

<a class="fedora-button" href="https://github.com/nexgen999/PS5-Fedora_Desktop-Edition/releases/latest">Download the latest version</a>

## Links and callouts

A plain link: [the project repository](https://github.com/nexgen999/PS5-Fedora).

!!! note "Note"
    The `note`, `tip`, `warning` and `danger` callouts all work.

!!! warning "Careful"
    Always double-check commands before publishing them.

## Tables

| Item        | Command         |
| ----------- | --------------- |
| Update      | `dnf upgrade`   |
| Clean up    | `dnf autoremove` |
