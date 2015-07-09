### Define iFrame Url 
It can be a doctor,clinic or category url.  
Visit hemengorus.com and find your page.
* http://www.hemengorus.com/doktor#/dr-mehmet-gungor-2
* http://www.hemengorus.com/klinik#/pakua
* http://www.hemengorus.com/kategori#/aracikurum

###How to Setup Full Screen Hemen Görüş Widget
1- Add Required CSS File
```sh
<link href="http://www.hemengorus.com/resources/css/widget.css" rel="stylesheet">
```
2- Add Required JS File
```sh
<script src="http://www.hemengorus.com/resources/js/widget.js"></script>
```
3- Add The Following Snippet Code in body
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
4- Add Button to Trigger Widget (it can be a link or a button)
```sh
<a href="#hemengorus">Hemen Görüş</a>
<button id="hemengorus">Hemen Görüş</button>
```
[See Live Demo](http://hemengorus.com/widget)
### How to Setup Slide Left Widget
1- Add Required CSS File
```sh
<link href="http://www.hemengorus.com/resources/css/widget.css" rel="stylesheet">
```
2- Add Required JS File
```sh
<script src="http://www.hemengorus.com/resources/js/widget.js"></script>
```
3- Add The Following Snippet Code in body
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
4- Add Button to Trigger Widget
```sh
<button class="randevuBtn" onclick="slideLeftWidget(this)"></button>
```
[See Live Demo](http://hemengorus.com/widget2)