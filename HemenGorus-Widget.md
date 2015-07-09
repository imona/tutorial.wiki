### Define iFrame Url 
Url can be a doctor,clinic or category page.  
Visit hemengorus.com and find your page url.
* http://www.hemengorus.com/doktor#/dr-mehmet-gungor-2 (Doctor Profile Page Url)
* http://www.hemengorus.com/klinik#/pakua (Clinic Page Url)
* http://www.hemengorus.com/kategori#/aracikurum (Category Page Url)

###How to Setup Full Screen Hemen Görüş Widget
1- Add Required CSS File
```sh
<link href="http://www.hemengorus.com/resources/css/widget.css" rel="stylesheet">
```
2- Add Required JS File
```sh
<script src="http://www.hemengorus.com/resources/js/widget.js"></script>
```
3- Add The Following Snippet Code in body and put your url to ``` <iframe src="YOUR_IFRAME_URL"></iframe> ```
```sh
<div id="hemengorusMainDiv">
    <button type="button" class="close">×</button>
    <iframe id="hemengorusIframe" src="YOUR_IFRAME_URL" width="648" height="640" frameborder="0" scrolling="yes"></iframe>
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
[See Live Demo Full Screen Hemen Görüş Widget](http://hemengorus.com/widget)
### How to Setup Slide Left Hemen Görüş Widget
1- Add Required CSS File
```sh
<link href="http://www.hemengorus.com/resources/css/widget.css" rel="stylesheet">
```
2- Add Required JS File
```sh
<script src="http://www.hemengorus.com/resources/js/widget.js"></script>
```
3- Add The Following Snippet Code in body and put your url to ``` <iframe src="YOUR_IFRAME_URL"></iframe> ```
```sh
<div class="hemengorusSlideLeftDiv" style="left: -664px;">
    <iframe id="hemengorusSlideIframe" src="YOUR_IFRAME_URL"  width="648" height="640" frameborder="0" scrolling="yes"></iframe>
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
[See Live Demo Slide Left Hemen Görüş Widget](http://hemengorus.com/widget2)