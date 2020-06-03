Images can be added and placed on the _left_, _right_, _center_ and _fit_ positions. For example:

```
{% include image-left name="spirals" image_path="/images/readme/spirals.png" %}
```
<p align="center">
	<img src"https://github.com/imagej/imagej.github.io/blob/jekyll-prototype/images/readme/image-left.png">
</p>

Replace `image-left` with:

- `image-right`
- `image-center`
- `image-fit`

To render the image on the right and center respectively. Fit renders the image in the center and stretches the image to the webpage. This is useful if you want a centered image that is very large and may render outside of the webpage on mobile devices.