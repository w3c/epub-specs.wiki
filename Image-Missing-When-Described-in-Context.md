
Brief Description: When an important image is adequately described in context by surrounding text, using `alt=""` The presence of a meaningful image is hidden from the At user.

## Background

The current ARIA in HTML Specification for the case when an image has `alt=""` states:

> img with alt="" role=presentation is NOT RECOMMENDED. No role or aria-* attributes except aria-hidden="true"

The current W3C validator will throw an error when an image has the `role="presentation"`. The validator in this case should throw a warning instead and there is already a [Github issue 1425](https://github.com/validator/validator/issues/1425) and soon to be pull request to resolve this issue.

This assumes all images with `alt=""` has an implicit role of presentation by default. The image element is removed from the accessibility tree thus resulting in nothing spoken to a Screen Reader /AT user (i.e., they have no idea the image even exists) which for purely decorative images is fine, however we have use cases where this is not the desired behavior.

## User’s Perspective

As a blind user, I do not want to be bothered with purely decorative images, and I want to know the location of an image as I encounter text that is describing the image.

As a blind user, I want to navigate to meaningful images. I can use JAWS and NVDA to simply hit `g` to be taken to a graphic (`img`). Many times text will say something like refer to figure 18. However, currently  I cannot navigate to an image when the `alt=""` is set.

As a blind user I get confused when I hear a figure caption, but no image is present. I read a figure caption, which many times provides a good description of the image in the figure, but to my surprise, there is no image reported by my screen reader.


## Publisher’s Perspective

As a publisher, in my workflow I want to identify images that are purely decorative and distinguish them from those that are adequately described in surrounding text.

I use tools such as Adobe's InDesign which marks all images with `alt=""` which in the current HTML validation scheme means my files are all compliant at least syntactically although would fail WCAG-A 1.1.1.


## Browser's Perspective

As a browser implementer, I want to use AI to add alt text to images, but I do not want to add alt text to images that are adequately described in surrounding text. I have no way of knowing if an image is described by surrounding text, or this image is purely decorative.

## Auditor's / Testing Perspective

As an auditor, I want to know if the author intended this image to be described or not. Did the author forget to include an alt text description or was there a conscious decision that this image is sufficiently described in the surrounding text, or that this image is truly decorative and should not be describe or the user informed of its existence.

## Resolving

Our working group have some ideas on how to resolve this issue, but we wanted to start by getting it documented.
