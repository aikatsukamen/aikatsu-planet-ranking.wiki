# jsonから画像をpng出力

- package.json
```json
{
  "name": "aikatsu-planet-ranking",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "glob": "^8.0.3",
  }
}
```

- index.js
```js
const glob = require("glob");
const fs = require("fs");
const crypto = require('crypto')

/** 画像の出力ディレクトリ。事前に作っておくこと */
const SAVE_ROOT = "./data";

const img = {};

function md5hex(str) {
  const md5 = crypto.createHash('md5')
  return md5.update(str, "base64").digest('hex')
}

glob("*_*.json", function (er, files) {
  for (const file of files) {
    console.log(file);
    const json = JSON.parse(fs.readFileSync(file).toString());

    for (const data of json.data) {
      const imgStr = data.imgb64.replace("data:image/png;base64,", "");
      // マイキャラ名
      const name = data.name.replace(/\?/g, "？").replace(/\!/g, "！");
      const md5 = md5hex(imgStr);

      const key = md5;
      if (!img[key]) {
        const filename = `${SAVE_ROOT}/${md5}.png`;
        fs.writeFileSync(filename, imgStr, "base64");
        img[key] = true;
      }

      if (data.partner && data.partner.imgb64) {
        const imgStr = data.partner.imgb64.replace("data:image/png;base64,", "");
        // マイキャラ名
        const name = data.partner.name.replace(/\?/g, "？");
        const md5 = md5hex(imgStr);

        const key = md5;
        if (img[key]) {
          const filename = `${SAVE_ROOT}/${md5}.png`;
          fs.writeFileSync(filename, imgStr, "base64");
          img[key] = true;
        }
      }
    }
  }
});
```

# pngをjpgにする

```python
from PIL import Image
import glob

png_list = glob.glob('{pngがあるディレクトリ}/*.png')

for pngfile in png_list:
  png = Image.open(pngfile)
  png.load() # required for png.split()
  jpgfile = pngfile.replace(".png", ".jpg")

  background = Image.new("RGB", png.size, (255, 255, 255)) # 背景色
  background.paste(png, mask=png.split()[3]) # 3 is the alpha channel

  background.save(jpgfile, 'JPEG', quality=80)
```
