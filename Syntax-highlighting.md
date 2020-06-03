Syntax highlighting (via [Rogue](https://github.com/rouge-ruby/rouge)) supporting over 100 different languages can be activated by adding the language used after the first ` ``` ` before the code block:

```
Python example:

```python
def update_progress(progress):
    barLength = 10 # Modify this to change the length of the progress bar
    status = ""
    if isinstance(progress, int):
        progress = float(progress)
    if not isinstance(progress, float):
        progress = 0
        status = "error: progress var must be float\r\n"
    if progress < 0:
        progress = 0
        status = "Halt...\r\n"
    if progress >= 1:
        progress = 1
        status = "Done...\r\n"
    block = int(round(barLength*progress))
    text = "\rPercent complete: [{0}] {1}% {2}".format( "#"*block + "-"*(barLength-block), progress*100, status)
    sys.stdout.write(text)
    sys.stdout.flush()
```

![Syntax highlighting](https://github.com/imagej/imagej.github.io/blob/jekyll-prototype/images/readme/syntax_highlighting.png)