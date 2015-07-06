### Full Screen Widget
Required CSS File
```sh
    <link href="http://www.hemengorus.com/resources/css/widget.css" rel="stylesheet">
```
Required JS File
```sh
<script src="http://www.hemengorus.com/resources/js/widget.js"></script>
```
Add The Following Snippet Code
```sh
<div id="hemengorusMainDiv">
    <button type="button" class="close">×</button>
    <iframe id="hemengorusIframe" width="648" height="640" frameborder="0" src="http://www.hemengorus.com/" scrolling="yes"></iframe>
</div>
```
Trigger Buttons
```sh
<a href="#hemengorus">Hemen Görüş</a>
<button id="hemengorus">Hemen Görüş</button>
```

### Slide Left Widget
Required CSS File
```sh
    <link href="http://www.hemengorus.com/resources/css/widget.css" rel="stylesheet">
```
Required JS File
```sh
<script src="http://www.hemengorus.com/resources/js/widget.js"></script>
```
Add The Following Snippet Code
```sh
<div class="hemengorusSlideLeftDiv" style="left: -664px;">
    <iframe width="648" height="640" frameborder="0" src="http://hemengorus.com/" scrolling="yes"></iframe>
</div>
```
Trigger Buttons
```sh
<button class="randevuBtn" onclick="slideLeftWidget(this)"></button>
```