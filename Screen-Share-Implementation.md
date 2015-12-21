### Put Chrome app addon id to global.js
Find   
WebSite[domain] = [language_code, site_title, org_name, screen_share_id]  

`WebSite['hemengorus'] = ['tr', 'Hemen Görüş','doctororg','jbionicdfmcpnfidljeplhehblhhhohi'];`

### Register ScreenSharing Id
We put this line in video-conference-utils. In this case, chromeExtensionId looks WebSite[domain][3] element.
// For Google Chrome only, register your extension by ID.  
// You can find it at chrome://extensions once the extension is installed.  
`OT.registerScreenSharingExtension('chrome', chromeExtensionId, 2);`

### Inline installation popup
In order to open google apps inline - installation popup, we also need to add "chrome-webstore-item" link in our page.  
I put this line into requiredCSSFiles.jsp

`<link rel="chrome-webstore-item" href="https://chrome.google.com/webstore/detail/jbionicdfmcpnfidljeplhehblhhhohi">`