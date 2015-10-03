### Simple installation

> Note: some features will be disabled.

1. Click "Channel Settings" header link and select "Admin Settings".
2. In "External Javascript" field enter JavaScript library URL given below:
   `https://dl.dropboxusercontent.com/s/2uks4pif8mx2qab/main-ready.js`
3. In "External CSS" field enter CSS library URL given below:
   `https://dl.dropboxusercontent.com/s/180y5d6mvlu8kd8/main.css`
4. Save changes - congratulations, your have just installed basic version of CyTube Plus!

### Customized, advanced installation

1. Open content of `main.js` file in a text editor.
2. Scroll down to configuration sections and configure library according to your wishes. All options are explained for non-advanced users.
3. Save customized JS library as well as `main.css` file to your file hosting (e.g. <i>Dropbox</i><sup>1</sup>) or to your own server<sup>2</sup>.
4. Enter your JS and CSS files location in "Channel Options", and save.

<sup>1</sup><i>Warning! Always use `dl.dropboxusercontent.com` URL instead of `www.dropbox.com`.</i><br/><sup>2</sup><i>Warning! You must be able to **access .js file directly** (browser's URL must contain `.js` extension, other extensions such `.php` etc. sometimes cause problems).</i>

**Additional recommended actions for more advanced users:**

1. Copy all files used by CyTube Plus (JS, CSS, images) to your own location (using my default URLs by many users may increase library responding time). Remember to change all necessary URL paths during library customization.