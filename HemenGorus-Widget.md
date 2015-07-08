### Define iFrame Url 
It can be a doctor,clinic or category url.  
Visit hemengorus.com and find your page.
* http://www.hemengorus.com/doktor#/dr-mehmet-gungor-2
* http://www.hemengorus.com/klinik#/pakua
* http://www.hemengorus.com/kategori#/aracikurum

### Full Screen Widget [Demo](http://hemengorus.com/widget)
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
    <div class="footer">
        <div style="text-align: center;">
            <small class="copyright">Powered by <a href="//hemengorus.com" target="_blank">hemengorus.com</a>
            </small>
        </div>
    </div>
</div>

```
Trigger Buttons
```sh
<a href="#hemengorus">Hemen Görüş</a>
<button id="hemengorus">Hemen Görüş</button>
```

### Slide Left Widget [Demo](http://hemengorus.com/widget2)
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
    <iframe id="hemengorusSlideIframe" width="648" height="640" frameborder="0" src="http://www.hemengorus.com/klinik#/pakua" scrolling="yes"></iframe>
    <div class="footer" style="width: 650px;">
        <div style="text-align: center;">
            <small class="copyright">Powered by <a href="//hemengorus.com" target="_blank">hemengorus.com</a>
            </small>
        </div>
    </div>
</div>
```
Trigger Buttons
```sh
<button class="randevuBtn" onclick="slideLeftWidget(this)"></button>
```